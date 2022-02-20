default fetch type for ManyToOne: EAGER

From the JPA 2.0 spec, the defaults are:

```

OneToMany: LAZY
ManyToOne: EAGER
ManyToMany: LAZY
OneToOne: EAGER
```
# Order.java
```java
    // one to many unidirectional mapping
    // default fetch type for OneToMany: LAZY
    @OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER, mappedBy = "order")
    private Set<OrderItem> orderItems = new HashSet<>();
```
* removed @JoinColumn annotation
* added mappedBy = "order"
# OrderItem.java
```java
 // default fetch type for ManyToOne: EAGER
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "order_id")
    private Order order;
```
# OneToManyMappingTest
no changes

