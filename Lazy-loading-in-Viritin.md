Viritin contains sophisticated solutions for "lazy loading" data from your backend services. You can/should use this technique when you connect a Table/ComboBox/Grid to a large set of rows/options. Using the lazy loading features in Viritin have been build as simple as possible, so it is easy to connect it to variety of "backends", but it is still better performing than e.g. JPAContainer.

Lazy loading is build using ListContainer and LazyList classes, and their sub-classes, but most often you don't need to use those classes directly. Instead you can, and it is suggested, that just bind your data source directly to the UI components.

Generally you'll have to implement two interfaces, most commonly with lambda expressions. *CountProvider* needs to return the amount of items available and *PagingProvider* will return a java.util.List of items, starting from a certain index.

## MTable and MGrid

Of these two components, using MTable is still the preferred: more mature and stable. The suggested way to do lazy loading with MTable and MGrid is to use *lazyloadFrom(...)* methods and a constructor with the explicit type parameter. Though, it is possible to iron out a line or two by using the constructors.

Note: If you don't provide the type parameter, and your listing is empty, properties are not show in header at all.

Next listing uses the extended version with sorting, against a Spring Data JPA repository. The non-sortable version contains only one parameter for the PagingProvider (first parameter), making the binding naturally even simpler.

    list = new MTable<>(Person.class);

    list.lazyLoadFrom(
            // entity fetching strategy
            (firstRow, asc, sortProperty) -> repo.findAllBy(
                    new PageRequest(
                            firstRow / PAGESIZE,
                            PAGESIZE,
                            asc ? Sort.Direction.ASC : Sort.Direction.DESC,
                            // fall back to id as "natural order"
                            sortProperty == null ? "id" : sortProperty
                    )
            ),
            // count fetching strategy
            () -> (int) repo.count(),
            PAGESIZE
    );

If you use the variations without page size, the default page size is 45. Note, that by default, that is **too small for full sized Grid**, causing Grid to do random access to the backend and causes issues with the lazy loading strategy. If you see too many queries to your backend, try increasing the page size.

Note: If you use the lazy listing in many places in your application, create a custom class to abstract the lazy loading code. E.g. *PersonListing extends MTable<Person>* in this case.

### Filtering listing

If your UI has a filtering for the listing, you can simply use the filtering data directly in your binding code. To notify the components of changed data, also call *refreshRows()* method, that will clear the cache in components.

## LazyComboBox

TODO
