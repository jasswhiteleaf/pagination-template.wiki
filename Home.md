# Server-side pagination — team guide

How to page list data on the server, and how the client should consume it across the three main patterns we use: numbered pages, RTK Query manual infinite (offset-based), RTK Query built-in `infiniteQuery` (page-based), and TanStack Query infinite.

---

## At a glance

The **API always paginates the same way** (`limit/offset` or `page/pageSize`). The UI picks one of four consumption patterns:

| # | Pattern | RTK/TanStack? | User sees |
|---|---------|--------------|-----------|
| 1 | Numbered pages | RTK `builder.query` | Prev / Next or page numbers |
| 2 | Manual infinite (offset) | RTK `builder.query` + `serializeQueryArgs` / `merge` | Load more / infinite scroll |
| 3 | Built-in infinite query | RTK `builder.infiniteQuery` | Load more / infinite scroll |
| 4 | TanStack infinite | `useInfiniteQuery` | Load more / infinite scroll |

Patterns 2, 3, and 4 all hit the **same list endpoint**. Infinite scroll is a client-side accumulation trick, not a separate API route.

---

## When to use which

### Numbered pages (Pattern 1)
Use by default. Switch to an infinite pattern only when the screen is a feed.

- The user needs to jump to a specific page, or see "showing 1–25 of 140"
- Rows are grouped (by day, actor, category) and each page is a meaningful chunk
- Admin or lookup tables where comparison across pages matters
- Print or export use cases

### Infinite scroll (Patterns 2, 3, 4)
- Chronological feeds: communications, notes, activity history, notifications
- Mobile / tablet where scroll is the primary gesture
- Jumping to "page 12" is not useful
- You want the first screenful fast and append as the user scrolls

**Pattern 2 vs 3** — use Pattern 3 (`builder.infiniteQuery`) for new infinite features whenever RTK Query v2.7+ is available. It has first-class `fetchNextPage` / `hasNextPage` semantics, automatic page accumulation, and no custom `serializeQueryArgs` / `merge` boilerplate. Pattern 2 is the older manual approach — keep it where it already exists, but prefer Pattern 3 going forward.

**Pattern 4** — use TanStack `useInfiniteQuery` in projects that do not use RTK Query or where TanStack Query is already the data-fetching layer.

Do **not** fetch the whole collection and paginate in the client. Do **not** add a special "infinite" route on the server.

---

## Backend contract (identical for all four patterns)

Every paginated list accepts:

```text
GET /resource?limit=25&offset=0&<filters>
```

or a page-based variant:

```text
GET /resource?page=1&pageSize=25&<filters>
```

and returns:

```json
{
  "success": true,
  "message": "Items fetched",
  "data": [],
  "pagination": {
    "total": 140,
    "totalItems": 140,
    "limit": 25,
    "offset": 0,
    "currentPage": 1,
    "totalPages": 6,
    "hasNextPage": true,
    "hasPrevPage": false,
    "startItem": 1,
    "endItem": 25
  }
}
```

`data` may be an array or an object that also carries a summary. `pagination` always comes from shared helpers (see below). Do not invent `page` vs `pageNumber` vs `skip` per endpoint.

### Shared helpers

```ts
export interface Pagination {
  limit: number;
  offset: number;
}

export function parsePagination(
  req: { query: Record<string, unknown> },
  opts: { defaultLimit?: number; maxLimit?: number } = {},
): Pagination {
  const defaultLimit = opts.defaultLimit ?? 25;
  const maxLimit = opts.maxLimit ?? 200;

  const rawLimit = Number(req.query.limit ?? defaultLimit);
  const rawOffset = Number(req.query.offset ?? 0);

  const limit = Number.isFinite(rawLimit)
    ? Math.max(1, Math.min(rawLimit, maxLimit))
    : defaultLimit;
  const offset = Number.isFinite(rawOffset) ? Math.max(0, rawOffset) : 0;

  return { limit, offset };
}

export function formatPagination(total: number, { limit, offset }: Pagination) {
  const safeLimit = Math.max(1, limit);
  const currentPage = Math.floor(offset / safeLimit) + 1;
  const totalPages = Math.max(1, Math.ceil(total / safeLimit));

  return {
    total,
    totalItems: total,
    limit,
    offset,
    currentPage,
    totalPages,
    hasNextPage: offset + limit < total,
    hasPrevPage: offset > 0,
    startItem: total === 0 ? 0 : offset + 1,
    endItem: Math.min(offset + limit, total),
  };
}
```

Default `limit` is **25**. Set `maxLimit` per endpoint. Never honour unbounded `limit` from the client.

### Controller — parse, call, respond

```ts
const pagination = parsePagination(req, { defaultLimit: 25, maxLimit: 200 });
const { type, dateFrom, dateTo, q } = req.query;

const result = await ItemService.list(
  { ownerId },
  {
    type: typeof type === "string" ? type : undefined,
    dateFrom: typeof dateFrom === "string" ? dateFrom : undefined,
    dateTo: typeof dateTo === "string" ? dateTo : undefined,
    q: typeof q === "string" ? q : undefined,
  },
  pagination,
);

res.status(200).json({
  success: true,
  message: "Items fetched",
  data: result.data,
  pagination: result.pagination,
});
```

### Service — count + page in parallel

```ts
async function list(scope, filters, pagination: Pagination) {
  const match = applyFilters(scope, filters);

  const [total, data] = await Promise.all([
    Model.countDocuments(match),
    Model.find(match)
      .sort({ createdAt: -1, _id: -1 }) // always stable sort
      .skip(pagination.offset)
      .limit(pagination.limit)
      .lean(),
  ]);

  return {
    data: data.map(toDto),
    pagination: formatPagination(total, pagination),
  };
}
```

**Scope vs filters.** If the base match uses `$or` (e.g. "owned **or** shared"), do not overwrite it with a search `$or`. That drops the scope and leaks other rows. Nest both clauses under `$and`:

```ts
if (match.$or) {
  match.$and = [{ $or: match.$or }, { $or: searchClauses }];
  delete match.$or;
} else {
  match.$or = searchClauses;
}
```

**Stable sort.** Without a deterministic sort, `skip`/`limit` duplicates or skips rows between pages. Always include `_id` as a tiebreaker.

**Summary totals (optional).** If a summary bar should stay stable while the user filters, compute the summary against the *scope only* (before transient filters). If it should reflect the current filter, compute it against the filtered match. Pick one and document it.

**Aggregation-based grouping.** If you paginate groups (`$group` → `$skip` → `$limit`), use `$facet` with a `$count` stage, then `formatPagination(totalGroups, pagination)`.

### Filter-options endpoint (optional)

Dropdown values come from the same scope as the list, not from hardcoded arrays:

```text
GET /resource/:id/filters
→ { types, years, statuses }
```

Use `Model.distinct("field", scopeMatch)` or a `$group` aggregate. Keep this in sync with the list's query params.

---

## Pattern 1 — Numbered pages (RTK `builder.query`)

RTK Query makes a fresh cache entry for each unique arg object. Changing the page changes `offset`, which is a new entry — the previous page rows are replaced. That is exactly what a traditional pager needs.

### API slice

```ts
getItems: builder.query<PaginatedResponse, ItemsQuery>({
  query: ({ ownerId, ...params }) => ({
    url: `/items/by-owner/${ownerId}`,
    params, // limit, offset, type, dateFrom, dateTo, q
  }),
  providesTags: (_r, _e, arg) => [{ type: "Items", id: arg.ownerId }],
});
```

No `serializeQueryArgs`, no `merge`. Plain query — RTK handles the rest.

### Hook

```ts
const PAGE_SIZE = 25;

const [filters, setFilters] = useState({ type: "", dateFrom: "", dateTo: "" });
const [paginationState, setPaginationState] = useState({
  currentPage: 1,
  totalPages: 1,
  totalItems: 0,
  hasNextPage: false,
  hasPrevPage: false,
});

const offset = (paginationState.currentPage - 1) * PAGE_SIZE;

const { data, isLoading, isFetching } = useGetItemsQuery(
  { ownerId, limit: PAGE_SIZE, offset, ...filters },
  { skip: !ownerId },
);

// Sync pagination envelope from the response
useEffect(() => {
  if (!data?.pagination) return;
  const p = data.pagination;
  const totalItems = p.totalItems ?? p.total ?? 0;
  const totalPages = Math.max(1, Math.ceil(totalItems / PAGE_SIZE));
  setPaginationState((prev) => ({
    ...prev,
    totalItems,
    totalPages,
    hasNextPage: prev.currentPage < totalPages,
    hasPrevPage: prev.currentPage > 1,
  }));
}, [data?.pagination]);

// Reset to page 1 when filters change
useEffect(() => {
  setPaginationState((prev) => ({ ...prev, currentPage: 1 }));
}, [filters.type, filters.dateFrom, filters.dateTo]);

const handlePageChange = (page: number) => {
  setPaginationState((prev) => ({ ...prev, currentPage: page }));
};
```

Rows on screen are **only the current page** — `data.data`. Never a growing list.

---

## Pattern 2 — Manual infinite (RTK `builder.query` + `serializeQueryArgs` / `merge`)

This is the older approach. Use it when you need fine-grained control over the cache shape (for example you also carry a summary object alongside the items array) or when upgrading to Pattern 3 is not practical.

The HTTP request is identical to Pattern 1. The cache plumbing differs:

1. **`serializeQueryArgs`** — cache key is `(id + filters)`, **excluding `offset`/`limit`**. Every page lands in the same cache entry.
2. **`merge`** — `offset === 0` replaces the list (first page or filter reset). Later pages append and deduplicate.
3. **`forceRefetch`** — trigger a real fetch when `offset` changes; otherwise RTK skips it (args appear identical to the cache key).
4. **Dedupe** — overlapping pages or a refetch can repeat row ids. Drop duplicates by a stable key.

### API slice

```ts
// Stable row key — adjust to your id field
const rowKey = (item: { id?: string; _id?: string }) => item.id ?? item._id ?? "";

function dedupe<T extends { id?: string; _id?: string }>(rows: T[] = []) {
  const seen = new Set<string>();
  return rows.filter((row) => {
    const key = rowKey(row);
    if (!key || seen.has(key)) return false;
    seen.add(key);
    return true;
  });
}

getItemsInfinite: builder.query<ItemsResponse, ItemsQuery>({
  query: ({ ownerId, ...params }) => ({
    url: `/items/by-owner/${ownerId}`,
    params, // includes limit and offset
  }),

  // ── Cache key: stable per (owner + filters), offset excluded ──
  serializeQueryArgs: ({ queryArgs }) => {
    const { ownerId, type, dateFrom, dateTo, q } = queryArgs;
    return JSON.stringify({ ownerId, type, dateFrom, dateTo, q });
  },

  // ── Merge: replace at offset 0, append otherwise ──
  merge: (currentCache, incomingData, { arg }) => {
    if (!currentCache?.data || (arg.offset ?? 0) === 0) {
      incomingData.data = dedupe(incomingData.data ?? []);
      return incomingData; // first page or filter reset — replace
    }
    currentCache.data = dedupe([
      ...(currentCache.data ?? []),
      ...(incomingData.data ?? []),
    ]);
    currentCache.pagination = incomingData.pagination;
    // Keep the initial summary so the bar stays stable
    if (!currentCache.summary?.total) {
      currentCache.summary = incomingData.summary;
    }
  },

  // ── Force a real fetch whenever offset changes ──
  forceRefetch: ({ currentArg, previousArg }) =>
    currentArg?.offset !== previousArg?.offset,

  providesTags: (_r, _e, arg) => [
    { type: "Items", id: arg.ownerId },
    { type: "Items", id: `inf-${arg.ownerId}` },
  ],
}),
```

### Hook

Track `loadedCount` (rows already fetched), not a page index. Filter changes reset it to `0` so `merge` takes the replace branch.

```ts
const PAGE_SIZE = 25;

const [loadedCount, setLoadedCount] = useState(0);
const [filters, setFilters] = useState({ type: "", dateFrom: "", dateTo: "" });

const { data, isLoading, isFetching } = useGetItemsInfiniteQuery(
  { ownerId, limit: PAGE_SIZE, offset: loadedCount, ...filters },
  { skip: !ownerId },
);

const hasMore = data?.pagination?.hasNextPage ?? false;

const fetchMore = () => {
  if (!isFetching && hasMore) setLoadedCount((n) => n + PAGE_SIZE);
};

const updateFilters = (next: Partial<typeof filters>) => {
  setLoadedCount(0); // triggers merge → replace
  setFilters((prev) => ({ ...prev, ...next }));
};

// isFetchingMore = actively loading a page beyond the first
const isFetchingMore = isFetching && loadedCount > 0;
```

### Mutations — invalidate both tags

```ts
invalidatesTags: (_r, _e, arg) => [
  { type: "Items", id: arg.ownerId },      // paged query
  { type: "Items", id: `inf-${arg.ownerId}` }, // infinite query
],
```

---

## Pattern 3 — Built-in infinite query (RTK `builder.infiniteQuery`) ✓ Preferred

RTK Query v2.7+ ships `builder.infiniteQuery`. It handles page accumulation internally. No `serializeQueryArgs`, `merge`, or `forceRefetch` boilerplate needed. `fetchNextPage` / `hasNextPage` are first-class return values.

The backend sends `page` + `pageSize` instead of `offset`/`limit`. The response must include `pagination.totalPages` so the hook can derive `hasNextPage`.

### API slice

```ts
getItemsInfinite: builder.infiniteQuery<
  PaginatedResponse,   // shape of one page's response
  ItemsQuery,          // your filter/arg type (no page needed — provided internally)
  number               // page param type
>({
  infiniteQueryOptions: {
    initialPageParam: 1,

    // Return the next page number, or undefined if we're on the last page
    getNextPageParam: (lastPage, _allPages, lastPageParam) => {
      const { pagination } = lastPage;
      if (!pagination) return undefined;
      return lastPageParam < pagination.totalPages ? lastPageParam + 1 : undefined;
    },

    // Optional: needed only if you support backwards paging
    getPreviousPageParam: (_firstPage, _allPages, firstPageParam) =>
      firstPageParam > 1 ? firstPageParam - 1 : undefined,
  },

  // RTK calls this once per page; pageParam starts at initialPageParam
  query: ({ queryArg, pageParam }) => {
    const { ownerId, pageSize = 25, q, ...rest } = queryArg;
    return {
      url: `/items/by-owner/${ownerId}`,
      params: { page: pageParam, pageSize, q, ...rest },
    };
  },

  providesTags: (_r, _e, arg) => [{ type: "Items", id: arg.ownerId }],
}),
```

### Hook

RTK accumulates all fetched pages under `data.pages`. Flatten them with `flatMap`.

```ts
export function useItemsInfinite({ ownerId, pageSize = 25 }) {
  const [searchQuery, setSearchQuery] = useState("");

  const {
    data: infiniteData,
    isLoading,
    isFetching,
    error,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
    refetch,
  } = useGetItemsInfiniteInfiniteQuery(
    { ownerId, pageSize, q: searchQuery || undefined },
    { skip: !ownerId },
  );

  // Flatten all accumulated pages into one array
  const items = useMemo(() => {
    if (!infiniteData?.pages) return [];
    return infiniteData.pages.flatMap((page) => page.data ?? []);
  }, [infiniteData]);

  // Pagination info from the last fetched page
  const pagination = useMemo(() => {
    if (!infiniteData?.pages?.length) return undefined;
    const lastPage = infiniteData.pages[infiniteData.pages.length - 1];
    return {
      ...lastPage.pagination,
      loadedCount: items.length, // convenience for "X of Y loaded"
    };
  }, [infiniteData, items.length]);

  const loadMore = useCallback(() => {
    if (hasNextPage && !isFetchingNextPage) {
      fetchNextPage();
    }
  }, [hasNextPage, isFetchingNextPage, fetchNextPage]);

  return {
    items,
    pagination,
    totalCount: pagination?.total ?? 0,
    loadMore,
    hasMore: hasNextPage ?? false,
    isLoading,
    isFetching,
    isLoadingMore: isFetchingNextPage,
    error,
    refetch,
    searchQuery,
    setSearchQuery,
  };
}
```

`isFetchingNextPage` is true only while loading additional pages, not the first. Use it to render a "loading more…" indicator without hiding the already-loaded rows.

Filter changes automatically reset the infinite query because the RTK cache key changes (new `queryArg`). You do not need to reset a counter manually.

---

## Pattern 4 — TanStack `useInfiniteQuery`

Use this in projects where TanStack Query (`@tanstack/react-query`) is the data-fetching layer instead of RTK Query.

### Setup

```ts
// queryClient.ts
import { QueryClient } from "@tanstack/react-query";

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: { staleTime: 30_000, retry: 1 },
  },
});
```

### API fetcher

A plain async function — no RTK slice needed.

```ts
interface ItemsResponse {
  success: boolean;
  data: Item[];
  pagination: {
    totalItems: number;
    totalPages: number;
    currentPage: number;
    hasNextPage: boolean;
  };
}

interface ItemsQuery {
  ownerId: string;
  page: number;
  pageSize?: number;
  type?: string;
  q?: string;
}

async function fetchItems(params: ItemsQuery): Promise<ItemsResponse> {
  const search = new URLSearchParams();
  search.set("page", String(params.page));
  search.set("pageSize", String(params.pageSize ?? 25));
  if (params.type) search.set("type", params.type);
  if (params.q) search.set("q", params.q);

  const res = await fetch(`/api/v2/items/by-owner/${params.ownerId}?${search}`);
  if (!res.ok) throw new Error(await res.text());
  return res.json();
}
```

### Hook

```ts
import { useInfiniteQuery, useQueryClient } from "@tanstack/react-query";

export function useItemsInfinite({
  ownerId,
  pageSize = 25,
  type,
  q,
}: {
  ownerId: string;
  pageSize?: number;
  type?: string;
  q?: string;
}) {
  const {
    data,            // { pages: ItemsResponse[], pageParams: number[] }
    isLoading,
    isFetching,
    error,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
    refetch,
  } = useInfiniteQuery({
    queryKey: ["items", ownerId, { type, q, pageSize }], // q/type in key → auto-resets on change
    queryFn: ({ pageParam }) =>
      fetchItems({ ownerId, page: pageParam as number, pageSize, type, q }),
    initialPageParam: 1,
    getNextPageParam: (lastPage) =>
      lastPage.pagination.hasNextPage
        ? lastPage.pagination.currentPage + 1
        : undefined,
    enabled: Boolean(ownerId),
    staleTime: 30_000,
  });

  // Flatten all pages into one array
  const items = useMemo(
    () => data?.pages.flatMap((page) => page.data) ?? [],
    [data],
  );

  const pagination = useMemo(() => {
    if (!data?.pages.length) return undefined;
    return data.pages[data.pages.length - 1].pagination;
  }, [data]);

  const loadMore = useCallback(() => {
    if (hasNextPage && !isFetchingNextPage) fetchNextPage();
  }, [hasNextPage, isFetchingNextPage, fetchNextPage]);

  return {
    items,
    pagination,
    totalCount: pagination?.totalItems ?? 0,
    loadMore,
    hasMore: hasNextPage ?? false,
    isLoading,
    isFetching,
    isLoadingMore: isFetchingNextPage,
    error,
    refetch,
  };
}
```

**Filter changes auto-reset.** TanStack reads `queryKey` to decide cache identity. When `type` or `q` changes, the key changes, so TanStack fetches page 1 fresh — no manual reset counter needed.

**Mutations / invalidation.**

```ts
const queryClient = useQueryClient();

// After a successful mutation:
queryClient.invalidateQueries({ queryKey: ["items", ownerId] });
```

---

## Decision cheatsheet

```text
New paginated list
        │
        ├─ Always: parsePagination + skip/limit + formatPagination on the backend
        │
        └─ Frontend
                ├─ Table + pager, jump-to-page, grouped rows
                │     → Pattern 1: builder.query + currentPage state
                │
                └─ Feed / timeline / mobile scroll
                        ├─ Using RTK Query (new code)
                        │     → Pattern 3: builder.infiniteQuery
                        │
                        ├─ Using RTK Query (existing manual infinite)
                        │     → Pattern 2: serializeQueryArgs + merge + loadedCount
                        │
                        └─ Using TanStack Query
                              → Pattern 4: useInfiniteQuery
```

| Do | Don't |
|----|--------|
| Paginate in the database | Load all rows and slice in the client |
| Use `parsePagination` / `formatPagination` everywhere | Invent `page` vs `pageNumber` vs `skip` per module |
| Reset the page/offset when filters change | Keep scrolling through the old filter's rows |
| Stable `sort` + unique row id | Unsorted `find()` with `skip` |
| Cap `maxLimit` per endpoint | Honour `limit=99999` from the client |
| Separate `/filters` route for dropdown values | Hard-code years or types that can drift |
| One list route for both paged and infinite UIs | Add a special "infinite" backend route |

---

## Checklist

**Backend**

- [ ] `parsePagination` in controller (`defaultLimit` + `maxLimit`)
- [ ] Service takes `{ limit, offset }`, not a page number
- [ ] Count + `skip`/`limit` in `Promise.all`
- [ ] Stable `sort` with `_id` tiebreaker
- [ ] `formatPagination(total, pagination)` on response
- [ ] Scope `$or` not clobbered by search `$or`
- [ ] Optional: `/filters` route for distinct dropdown values
- [ ] Index on match fields + sort field

**Pattern 1 — numbered pages**

- [ ] Plain `builder.query` (no merge)
- [ ] `offset = (currentPage - 1) * pageSize`
- [ ] Reset `currentPage` to 1 when filters change
- [ ] Screen renders only current page rows

**Pattern 2 — manual infinite (RTK)**

- [ ] `serializeQueryArgs` excludes `offset` / `limit`
- [ ] `merge` replaces at `offset === 0`, appends otherwise
- [ ] `forceRefetch` when `offset` changes
- [ ] Dedupe by stable row id
- [ ] `loadedCount` resets to `0` on filter change
- [ ] Mutations invalidate both paged tag and `inf-` tag

**Pattern 3 — `builder.infiniteQuery` (RTK) ✓ Preferred**

- [ ] `initialPageParam: 1`
- [ ] `getNextPageParam` returns `undefined` on the last page
- [ ] Hook flattens `data.pages` with `flatMap`
- [ ] Pagination info read from `data.pages[last]`
- [ ] `loadMore` guards on `hasNextPage && !isFetchingNextPage`
- [ ] Filter state included in `queryArg` so cache resets automatically

**Pattern 4 — TanStack `useInfiniteQuery`**

- [ ] Filters in `queryKey` so key changes reset to page 1 automatically
- [ ] `initialPageParam: 1`
- [ ] `getNextPageParam` returns `undefined` on the last page
- [ ] `fetchNextPage` guarded on `hasNextPage && !isFetchingNextPage`
- [ ] Mutations call `queryClient.invalidateQueries({ queryKey: ["resource", id] })`
