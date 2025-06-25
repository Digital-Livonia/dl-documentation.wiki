## 📝 Summary

The `/search` page performs a multi-source combined search, following these steps:

1. **Server-side data preparation** – Retrieves the search term (`query`) and the number of ETERA dataset results (`eteraCount`).
2. **Client-side metadata loading** – Loads metadata with preset fields and filters; optionally caches results using `sessionStorage`.
3. **Search execution** – For each collection, the system dynamically generates filters using the `generateQuery` function that creates `_or`-type search filters based on preset fields.
4. **Displaying results** – Results are shown per collection. If `eteraCount > 0`, it’s displayed in a separate block.

The search logic is based on preset configurations, filters, and dynamically generated Directus API queries.

---

## 🔍 Query Initiation

The search is triggered by the `SearchBar` component, using the `handleQueryString(queryString)` function to update the URL query parameter. This triggers `router.reload()`, which then calls `getServerSideProps` on the server.

```js
const handleQueryString = (queryString) => {
  setDataItems(null);
  router.push({ pathname: "/search", query: { query: queryString } }).then(() => {
    router.reload();
  });
};
```

---

## ⚙️ `getServerSideProps`

This server-side function loads the following:

- Search query
- All public databases (`getPublicDatabaseNames`)
- ETERA result count (via `searchData`)

```js
export async function getServerSideProps({ locale, query }) {
  const q = query.query ? query.query : null;
  const publicDatabaseNames = await getPublicDatabaseNames();
  const eteraResponse = await searchData(q, 1, 1);
  const eteraCount = eteraResponse.data.results.count;

  return {
    props: {
      publicDatabaseNames,
      locale,
      q,
      eteraCount,
    },
  };
}
```

---

## 📦 Metadata Loading (useEffect #1)

Once the `relations` context is available, the system calls `handleInitialDataFetch` which loads for each collection:

- Preset fields (`list`, `grid`, `detail`, `map`)
- Metadata (via `getCollectionTranslatedFieldsAndSubFields`)
- Filters (via `getCollectionDataByPresetBookmark`)

```js
useEffect(() => {
  if (relations) {
    handleInitialDataFetch();
  }
}, [relations]);
```

Metadata is stored in `sessionStorage` to avoid repeated loading.

---

## 🔄 Result Loading (useEffect #2)

When both `queryString` and `collectionsData` are available, `handleDataFetch` is executed:

- Queries each collection
- Optionally includes the ETERA block
- Stores results via `setDataItems`

```js
useEffect(() => {
  setDataItems(null);
  setIsLoading(true);
  if (queryString && queryString.length && collectionsData) {
    handleDataFetch(queryString, eteraCount, collectionsData, locale);
  }
}, [queryString, collectionsData, locale]);
```

---

## 📚 `fetchDataForMultipleCollectionsSearch`

Loops through all collections and calls `getDataForMultipleCollectionsSearch`. If results exist, they are combined:

```js
export const fetchDataForMultipleCollectionsSearch = async (
  collectionsData,
  locale,
  q,
) => {
  const objList = []

  for (const col of collectionsData) {
    const { idArray, items, filterCount } = await getDataForMultipleCollectionsSearch(col, locale, q);

    if (items && Object.keys(items).length > 0) {
      const obj = createObjectForMultipleCollectionsSearch(
        col.collectionLabelWithTranslations,
        col.collection,
        col.type,
        items,
        idArray,
        filterCount,
        col.slug
      );
      objList.push(obj);
    }
  }

  return objList;
};
```

---

## 🧠 `getDataForMultipleCollectionsSearch`

This function:

- Calls `generateQuery` to create a search filter
- Sends a Directus API query using preset fields
- Returns:
  - `items`: fields with values
  - `idArray`: result IDs
  - `filterCount`: number of matches

It is a core part of building and collecting query results.

---

## 🔧 `generateQuery`

A dynamic filter generator that builds an `_or` filter for Directus:

```js
const generateQuery = (queryFields, query, collection, locale) => {
  const filters = queryFields.map((field) => {
    if (field.type === 'text' || field.type === 'string') {
      return { [field.name]: { _ilike: `%${query}%` } };
    }
    if (field.type === 'integer' && !isNaN(query)) {
      return { [field.name]: { _eq: Number(query) } };
    }
    if (field.type === 'translations') {
      return { [`${field.name}.${locale}`]: { _ilike: `%${query}%` } };
    }
    return null;
  }).filter(Boolean);

  return { _or: filters };
};
```

---

## 📡 ETERA Query

ETERA data is retrieved through a separate API using `searchData`. It is not part of the Directus collections and is only included if there are results:

```js
if (eteraCount > 0) {
  const eteraObj = {
    collection: "etera",
    filterCount: eteraCount,
    data: [],
    type: "texts",
  };
  directusData.unshift(eteraObj);
}
```

---

## 🖥️ Displaying Results

If `dataItems` exist and `isLoading === false`, each is rendered using `SearchPageResultsElement`:

```js
{dataItems.map((item, i) => (
  <SearchPageResultsElement
    key={`search-result-${i}`}
    item={item}
    locale={locale}
    asPath={asPath}
    query={queryString}
  />
))}
```

---

## 🧾 Final Summary

- The initial query (ETERA + public databases) runs on the server.
- Metadata and presets are loaded on the client.
- Filters are dynamically generated using `generateQuery`.
- Results from multiple collections are combined and displayed.
- ETERA is a special case: only count is retrieved, but it’s still shown in the UI.

This architecture enables dynamic, localized search across datasets using component- and preset-dependent query logic.
