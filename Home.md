# Server-side pagination and infinite query

How to page list data on the server, and how the client should consume it.

The **API always paginates the same way** (`limit` + `offset`). The UI then chooses one of two patterns:

| UI | User sees | Typical screens |
|----|-----------|-----------------|
| Numbered pages | Page 1, 2, 3… Previous / Next | Admin tables, lookups, grouped history |
| Infinite scroll | Keep scrolling / Load more | Feeds, timelines, mobile lists |

Infinite scroll is **not** a second API. It is a client cache that appends pages from the same list endpoint.

---

## When to use which

Default to **numbered pages**. Use **infinite scroll** only when the screen is a feed.

**Numbered pages** when:

- The user needs to jump to a specific page, or see “showing 1–25 of 140”
- The layout is a table with a pager
- Rows are grouped (for example by day) and each page is a meaningful chunk
- The list is a lookup or admin screen, not something people read top-to-bottom

**Infinite scroll** when:

- The list is chronological and people read it like a feed
- Mobile / tablet scroll is the main interaction
- Jumping to “page 12” is not useful
- You want the first screenful fast, then append as they scroll

Do **not** use infinite scroll when the user must compare across pages, print a specific page, or jump around a large result set.

Do **not** fetch the whole collection and paginate in the browser.

---

## Backend contract (same for both UIs)

Every paginated list accepts:

```text
GET /resource?limit=25&offset=0&<filters>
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

`data` may be an **array**, or an **object** that also carries a summary:

```json
{
  "data": {
    "items": [],
    "summary": { "total": 140, "open": 12 },
    "pagination": { }
  }
}
```

Either way, `pagination` always comes from one shared helper (`formatPagination`). Do not invent a custom `{ page, pageSize }` query shape per endpoint.

### Shared helpers

Parse query params in the controller. Never trust a raw `limit`.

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

Default `limit` is **25**. Cap `maxLimit` per endpoint. Never honour `limit=99999` from the client.

### Controller: parse, then call the service

Controllers stay thin.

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

### Service: count + page in parallel

1. Build a **scope** match (owner, tenant, category). This does not change while the user pages.
2. Fold **transient filters** (type, date range, search) on top of that scope.
3. Run **count** and **find (skip/limit)** together. Add a summary query if the UI needs one.
4. Return `{ data, pagination: formatPagination(total, pagination) }`.

```ts
async function list(scope, filters, pagination: Pagination) {
  const match = applyFilters(scope, filters);

  const [total, data] = await Promise.all([
    Model.countDocuments(match),
    Model.find(match)
      .sort({ createdAt: -1, _id: -1 }) // stable sort
      .skip(pagination.offset)
      .limit(pagination.limit)
      .lean(),
  ]);

  return {
    data,
    pagination: formatPagination(total, pagination),
  };
}
```

**Scope vs filters.** If the scope already uses `$or` (for example “owned by me **or** shared with me”), do not overwrite it with a search `$or`. That drops the scope and can leak other people’s rows. Fold extra `$or`s into `$and`.

```ts
function applyFilters(baseMatch, filters) {
  const match = { ...baseMatch };

  if (filters.type) match.type = filters.type;
  if (filters.dateFrom || filters.dateTo) {
    match.createdAt = {};
    if (filters.dateFrom) match.createdAt.$gte = new Date(filters.dateFrom);
    if (filters.dateTo) match.createdAt.$lte = new Date(filters.dateTo);
  }

  if (filters.q?.trim()) {
    const rx = new RegExp(escapeRegex(filters.q.trim()), "i");
    const searchOr = [{ title: rx }, { body: rx }];

    if (match.$or) {
      match.$and = [{ $or: match.$or }, { $or: searchOr }];
      delete match.$or;
    } else {
      match.$or = searchOr;
    }
  }

  return match;
}
```

**Stable sort.** `skip` / `limit` without a deterministic sort duplicates or skips rows between pages. Always include a unique-enough key (`createdAt` + `_id`).

**Count the filtered set.** `total` and `hasNextPage` must reflect scope **plus** filters, not the unfiltered collection.

**Summary (optional).** If a summary bar should stay stable while the user filters, count against the **scope** only. If it should show filtered totals, count against the filtered match. Pick one and keep it consistent.

**Aggregations.** If you paginate groups (not raw rows), `$skip` / `$limit` after `$group`, then `formatPagination(totalGroups, pagination)`.

### Filter options are a separate endpoint

Do not hard-code dropdown values in the UI. Distinct values come from the same scope as the list:

```text
GET /resource/:id/filters
→ { types, years, months }
```

Keep this query aligned with the list filters so the UI never offers a value that cannot match.

---

## Frontend: numbered pages

RTK Query treats each `offset` as a **new cache entry**. Changing the page **replaces** the rows. That is what you want for a pager.

### API slice

Plain `builder.query` — no `serializeQueryArgs`, no `merge`:

```ts
getItems: builder.query({
  query: ({ id, ...params }) => ({
    url: `/items/by-owner/${id}`,
    params, // limit, offset, type, dateFrom, dateTo, q
  }),
  providesTags: (_r, _e, arg) => [{ type: "Items", id: arg.id }],
});
```

### Hook

Keep `currentPage` in local state. Derive `offset` from it. Reset to page 1 when filters change.

```ts
const PAGE_SIZE = 25;

const [filters, setFilters] = useState({ type: "", dateFrom: "", dateTo: "" });
const [paginationState, setPaginationState] = useState({
  currentPage: 1,
  totalPages: 1,
  totalItems: 0,
  itemsPerPage: PAGE_SIZE,
  hasNextPage: false,
  hasPrevPage: false,
});

const offset = (paginationState.currentPage - 1) * PAGE_SIZE;

const { data, isLoading, isFetching } = useGetItemsQuery(
  { id: ownerId, limit: PAGE_SIZE, offset, ...filters },
  { skip: !ownerId },
);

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

useEffect(() => {
  setPaginationState((prev) => ({ ...prev, currentPage: 1 }));
}, [filters.type, filters.dateFrom, filters.dateTo]);

const handlePageChange = (page: number) => {
  setPaginationState((prev) => ({ ...prev, currentPage: page }));
};
```

The UI binds Previous / Next (or page numbers) to `handlePageChange`. Rows on screen are **only the current page**, never a growing list.

---

## Frontend: infinite scroll

The HTTP request is identical (`limit` + `offset`). The difference is the RTK cache:

1. **`serializeQueryArgs`** — cache key is `(id + filters)` only. **Leave `offset` / `limit` out** so every page lands in one cache entry.
2. **`merge`** — `offset === 0` replaces the list (first page or filter reset). Later pages **append**.
3. **`forceRefetch`** — refetch when `offset` changes; otherwise RTK thinks the args are the same and skips the request.
4. **Dedupe** — overlapping pages or a refetch can repeat ids; drop duplicates by a stable row key.

### API slice

```ts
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

getItemsInfinite: builder.query({
  query: ({ id, ...params }) => ({
    url: `/items/by-owner/${id}`,
    params,
  }),

  serializeQueryArgs: ({ queryArgs }) => {
    const { id, type, dateFrom, dateTo, q } = queryArgs;
    return JSON.stringify({ id, type, dateFrom, dateTo, q });
  },

  merge: (currentCache, incomingData, { arg }) => {
    if (!currentCache?.data || (arg.offset ?? 0) === 0) {
      incomingData.data = dedupe(incomingData.data ?? []);
      return incomingData;
    }
    currentCache.data = dedupe([...(currentCache.data ?? []), ...(incomingData.data ?? [])]);
    currentCache.pagination = incomingData.pagination;
  },

  forceRefetch: ({ currentArg, previousArg }) =>
    currentArg?.offset !== previousArg?.offset,

  providesTags: (_r, _e, arg) => [{ type: "Items", id: `inf-${arg.id}` }],
});
```

If `data` is an object (`{ items, summary, pagination }`), merge `items` the same way and keep the first summary unless you want it to update per page.

### Hook

Track **how many rows are already loaded**, not a page index. `fetchMore` adds `pageSize` to that count. Filter changes reset it to `0` so `merge` takes the replace branch.

```ts
const PAGE_SIZE = 25;

const [loadedCount, setLoadedCount] = useState(0);
const [filters, setFilters] = useState({ type: "", dateFrom: "", dateTo: "" });

const { data, isLoading, isFetching } = useGetItemsInfiniteQuery(
  {
    id: ownerId,
    limit: PAGE_SIZE,
    offset: loadedCount, // 0, 25, 50, …
    ...filters,
  },
  { skip: !ownerId },
);

const hasMore = data?.pagination?.hasNextPage ?? false;

const fetchMore = () => {
  if (!isFetching && hasMore) setLoadedCount((n) => n + PAGE_SIZE);
};

const updateFilters = (next: Partial<typeof filters>) => {
  setLoadedCount(0); // first page → merge replaces
  setFilters((prev) => ({ ...prev, ...next }));
};
```

The list UI calls `fetchMore` on scroll or “Load more”. `isFetchingMore` is `isFetching && loadedCount > 0`.

### Mutations

Invalidate **both** the paged tag and the infinite tag, or the feed stays stale:

```ts
invalidatesTags: (_r, _e, arg) => [
  { type: "Items", id: arg.ownerId },
  { type: "Items", id: `inf-${arg.ownerId}` },
];
```

---

## Decision cheatsheet

```text
New list endpoint
        │
        ├─ Always: parsePagination + skip/limit + formatPagination
        │
        └─ Frontend
                ├─ Table + pager, jump-to-page, grouped rows
                │     → builder.query + currentPage state
                │
                └─ Feed / timeline / mobile scroll
                      → serializeQueryArgs + merge + loadedCount
```

| Do | Don't |
|----|--------|
| Paginate in the database (`skip` / `limit` or `$facet`) | Load all rows and slice in the client |
| Reuse `parsePagination` / `formatPagination` | Invent `page` vs `pageNumber` vs `skip` per module |
| Reset to offset `0` when filters change | Keep paging through the old filter’s results |
| Stable sort + unique row ids | Unsorted `find()` with skip |
| Cap `maxLimit` | Honour unbounded `limit` from the client |
| Separate `/filters` endpoint for dropdowns | Hard-code types/years that drift from the data |
| One list endpoint for both UIs | Add a special “infinite” route |

---

## Checklist

**Backend**

- [ ] `parsePagination` in the controller (`defaultLimit` + `maxLimit`)
- [ ] Service takes `{ limit, offset }`, not a page number
- [ ] Count + `skip`/`limit` in `Promise.all`
- [ ] Stable `sort`
- [ ] `formatPagination(total, pagination)` on the response
- [ ] Scope match cannot be overwritten by search `$or`
- [ ] Optional: `GET …/filters` for distinct dropdown values
- [ ] Indexes that support the match + sort

**Frontend — numbered pages**

- [ ] Plain `builder.query` (no merge)
- [ ] `offset = (currentPage - 1) * pageSize`
- [ ] Reset `currentPage` to 1 when filters change
- [ ] Screen shows only the current page

**Frontend — infinite scroll**

- [ ] `serializeQueryArgs` excludes `offset` / `limit`
- [ ] `merge` replaces at `offset === 0`, appends otherwise
- [ ] `forceRefetch` when `offset` changes
- [ ] Dedupe by stable id
- [ ] `loadedCount` resets to `0` on filter change
- [ ] Mutations invalidate both the paged tag and the `inf-` tag

