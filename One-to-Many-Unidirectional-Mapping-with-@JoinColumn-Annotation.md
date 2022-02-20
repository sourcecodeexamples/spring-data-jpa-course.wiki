# Order.java
```java
    @OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER)
    @JoinColumn(name = "order_id", referencedColumnName = "id")
    private Set<OrderItem> orderItems = new HashSet<>();
```
Added @JoinCloumn
```
    @JoinColumn(name = "order_id", referencedColumnName = "id")
```
# OrderItem.java
No change
# OneToManyUnidirectionalMappingTest
No Change