# Pagination on Other Platforms

## Pagination

The pagination framework built into CedarCommon was originally designed for use with Objectify3 and the GAE datastore.  However, it's general enough that you can use it for other types of datastores.  For instance, I have used it with an [H2](http://www.h2database.com/) embedded SQL database using [Mybatis](https://github.com/mybatis).

The trick is to create a string "cursor" value that you can put into `Pagination.current`.  For GAE, the datastore gives you a native cursor string.  For other platforms, you need to construct a string that contains equivalent information.  Using Mybatis, I made it work by saving off the equivalent of the `RowBounds` object, although I ended up with a separate class because `RowBounds` is read-only and its attributes can only be set via the constructor.

Roughly speaking, this is what I had to do in my DAO:

```
#!java
RowBounds rowBounds = getRowBounds(pagination);
List<Whatever> list = transaction.getSession().selectList(statement, parameter, rowBounds);
PaginatedResults<Whatever> = createPaginatedResults(pagination, rowBounds, list);
```

Here is the related utility code, which follows the pattern of the GAE code in [`PaginationUtils`](https://bitbucket.org/cedarsolutions/cedar-common/src/tip/gae/com/cedarsolutions/dao/gae/impl/PaginationUtils.java?at=default).

```
#!java
/** Create paginated results based on a list. */
protected static <T> PaginatedResults<T> createPaginatedResults(Pagination pagination, 
                                                                RowBounds rowBounds, List<T> list) {
    String current = getCurrentLocation(rowBounds);
    String next = getNextLocation(pagination, rowBounds, list);

    PaginatedResults<T> results = new PaginatedResults<T>();
    results.addAll(list);
    results.setPagination(pagination.copy());
    results.getPagination().update(current, next, list.size());

    return results;
}

/** Create row bounds from pagination. */
protected static RowBounds getRowBounds(Pagination pagination) {
    if (!StringUtils.isEmpty(pagination.getCurrent())) {
        PaginationLocation parsed = new Gson().fromJson(pagination.getCurrent(), PaginationLocation.class);
        return new RowBounds(parsed.getOffset(), parsed.getLimit());
    } else {
        return new RowBounds(0, pagination.getPageSize());
    }
}

/** Get the current location based on the row bounds that are in effect. */
protected static String getCurrentLocation(RowBounds rowBounds) {
    PaginationLocation location = new PaginationLocation();
    location.setOffset(rowBounds.getOffset());
    location.setLimit(rowBounds.getLimit());
    return new Gson().toJson(location);
}

/** Get the location to use when the user asks pagination for the next page. */
protected static <T> String getNextLocation(Pagination pagination, 
                                            RowBounds rowBounds, List<T> list) {
    if (list.isEmpty() || list.size() < pagination.getPageSize()) {
        return null;  // null means that there is no next page
    } else {
        PaginationLocation location = new PaginationLocation();
        location.setOffset(rowBounds.getOffset() + pagination.getPageSize());
        location.setLimit(rowBounds.getLimit());
        return new Gson().toJson(location);
    }
}

/** Pagination location, equivalent to RowBounds but serializable to JSON. */
protected static class PaginationLocation {
    private int offset;
    private int limit;

    public int getOffset() {
        return this.offset;
    }

    public void setOffset(int offset) {
        this.offset = offset;
    }

    public int getLimit() {
        return this.limit;
    }

    public void setLimit(int limit) {
        this.limit = limit;
    }
}
```