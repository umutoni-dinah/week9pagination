# Week 9 · Day 4: Pagination & Infinite Scroll

## Activity: Three ways to browse 194 products

The app uses DummyJSON products and loads them in batches of 12. The total is 194 products, so numbered pagination has 17 pages: 16 pages of 12 products and a final page of 2.

### 1. Numbered pagination

- **How it works:** The current page determines the `skip` offset. For example, page 2 requests 12 products starting after the first 12.
- **React Query:** Each page has its own query key. `keepPreviousData` keeps the current products visible while the next page loads, and the next page is prefetched.
- **URL:** The page is stored in the `page` query parameter. I confirmed that selecting page 2 updates the URL and browser Back returns to page 1.
- **Advantage:** I can jump to a specific page, revisit it, or share its URL.
- **Problem:** Browsing requires clicking between pages, and the user must choose a page.

### 2. Load more

- **How it works:** `useInfiniteQuery` loads the first 12 products. The button requests the next batch and appends it to the existing list.
- **Progress:** The page shows how many products have loaded out of 194.
- **Advantage:** The user controls when more products load, and the list remains continuous.
- **Problem:** Reaching products further down requires repeated clicks, and returning to a particular item can take scrolling.

### 3. Infinite scroll

- **How it works:** `useInfiniteQuery` loads more products when an `IntersectionObserver` sentinel approaches the viewport.
- **Fallback:** A “Load more” button is available while more products remain. It is hidden once all products have loaded.
- **Advantage:** Browsing continues naturally without clicking for each batch.
- **Problem:** It can be harder to return to a particular product or reach the page footer. Automatic loading can also make it easy to lose your place.
- **Observed:** Products loaded automatically as I scrolled. At the end, the page showed “You’ve seen all the products,” so the fallback button was no longer needed.

## Pagination API notes

DummyJSON uses offset-style pagination with `limit` and `skip`:

```text
GET /products?limit=12&skip=12
```

For a one-based page number:

```text
skip = (page - 1) * limit
totalPages = Math.ceil(total / limit)
```

Offset pagination can jump to a page, but inserts or removals in changing data can shift results. Cursor pagination requests items after a cursor and is often better for frequently changing feeds, but it does not naturally support jumping to an arbitrary page.

## Pattern choice

- Use **numbered pagination** for search results, tables, and product catalogs where users may want to revisit or compare specific pages.
- Use **Load more** when a continuous list is useful but users should control when it grows.
- Use **infinite scroll** for feed-style browsing where uninterrupted scrolling matters.

## Accessibility and responsive check

The numbered pagination uses a labeled navigation region and marks the current page. The infinite-scroll page should keep its “Load more” fallback available while more products remain.

I tested the pages in a desktop browser. A phone-sized layout check is still to be done.

## Cache observation Week9 Day 5:

- Query: `["products", "infinite", {"view":"load-more"}]`
- Devtools status: Fresh
- Observers: 1
- Switching away and back: the page appeared to reload; the query was still fresh when checked.
- Last updated: 3:28:14 PM

- Query observed: `["products", "infinite", {"view":"load-more"}]`
- While the Load more page was open, the query was **Fresh** with **1 observer**.
- The query's `gcTime` was `300000` ms (5 minutes).
- After navigating away, the query became **Inactive** with **0 observers**. It remained in the cache and was also **Stale**.
- Switching to another browser tab and returning made the page appear to reload, but the query was still Fresh when checked. I could not confirm whether it refetched.
- Returning to the Load more page made its query active again and refreshed the data; Devtools showed Fresh, 1 observer, last updated at 3:57:42 PM.
- After switching to another tab and returning, the Load more query was Stale and its Last Updated time remained 4:00:09 PM; no refetch was visible.
- Reconnect trigger: while the Load More query was stale, going offline and then back online started a fetch.