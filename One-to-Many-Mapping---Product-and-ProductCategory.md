# ProductCategory
```java
package net.javaguides.springdatajpacourse.entity;

import javax.persistence.*;
import java.util.Set;

@Entity
@Table(name="product_categories")
public class ProductCategory {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id")
    private Long id;

    @Column(name = "category_name")
    private String categoryName;

    @Column(name = "category_description")
    private String categoryDescription;

//    @OneToMany(cascade = CascadeType.ALL,
//            mappedBy = "category", fetch = FetchType.LAZY)
//    private Set<Product> products;

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getCategoryName() {
        return categoryName;
    }

    public void setCategoryName(String categoryName) {
        this.categoryName = categoryName;
    }

    public String getCategoryDescription() {
        return categoryDescription;
    }

    public void setCategoryDescription(String categoryDescription) {
        this.categoryDescription = categoryDescription;
    }

//    public Set<Product> getProducts() {
//        return products;
//    }
//
//    public void setProducts(Set<Product> products) {
//        this.products = products;
//    }

    @Override
    public String toString() {
        return "ProductCategory{" +
                "id=" + id +
                ", categoryName='" + categoryName + '\'' +
                ", categoryDescription='" + categoryDescription + '\'' +
             //   ", products=" + products +
                '}';
    }
}
```
# Product
```java
package net.javaguides.springdatajpacourse.entity;

import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;

import javax.persistence.*;
import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.Date;

@Entity
//@NamedNativeQuery(
//        name = "Product.findBySku",
//        query = "SELECT * from PRODUCTS WHERE sku =:sku",
//        resultClass = Product.class
//)

//@org.hibernate.annotations.NamedNativeQueries({
//        @org.hibernate.annotations.NamedNativeQuery(
//                name = "Product.findBySku",
//                query = "SELECT * from PRODUCTS WHERE sku =:sku",
//                resultClass = Product.class
//        ),@org.hibernate.annotations.NamedNativeQuery(
//            name = "Product.findByPrice",
//            query = "SELECT * from PRODUCTS WHERE price =:price",
//            resultClass = Product.class
//        )
//})

//@NamedQuery(name = "Product.findBySku",
//            query = "SELECT p from Product p WHERE p.sku =:sku"
//)
//@NamedQueries(
//        {
//                @NamedQuery(name = "Product.findAllOrderByNameDesc",
//                        query = "SELECT p from Product p ORDER BY p.name DESC"
//                ),
//                @NamedQuery(name = "Product.findByPrice",
//                        query = "SELECT p from Product p WHERE p.price =:price"
//                )
//        }
//)
@Table(
        name = "products",
        schema = "ecommerce",
        uniqueConstraints = {
                @UniqueConstraint(
                        name = "sku_unique",
                        columnNames = "sku"
                )
        }
)
public class Product {

    @Id
    @GeneratedValue(
            strategy = GenerationType.SEQUENCE,
            generator = "product_generator"
    )

    @SequenceGenerator(
            name = "product_generator",
            sequenceName = "product_sequence_name",
            allocationSize = 1
    )
    private Long id;

    @Column(name = "sku")
    private String sku;

    @Column(name = "name")
    private String name;

    @Column(name = "description")
    private String description;

    @Column(name = "price")
    private BigDecimal price;

    @Column(name = "image_url")
    private String imageUrl;

    @Column(name = "active")
    private boolean active;

    @Column(name = "date_created")
    @CreationTimestamp
    private LocalDateTime dateCreated;

    @Column(name = "last_updated")
    @UpdateTimestamp
    private LocalDateTime lastUpdated;

//    @ManyToOne
//    @JoinColumn(name = "categoryId",
//            referencedColumnName = "id",
//            nullable = false)
//    private ProductCategory category;

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getSku() {
        return sku;
    }

    public void setSku(String sku) {
        this.sku = sku;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }

    public BigDecimal getPrice() {
        return price;
    }

    public void setPrice(BigDecimal price) {
        this.price = price;
    }

    public String getImageUrl() {
        return imageUrl;
    }

    public void setImageUrl(String imageUrl) {
        this.imageUrl = imageUrl;
    }

    public boolean isActive() {
        return active;
    }

    public void setActive(boolean active) {
        this.active = active;
    }

    public LocalDateTime getDateCreated() {
        return dateCreated;
    }

    public void setDateCreated(LocalDateTime dateCreated) {
        this.dateCreated = dateCreated;
    }

    public LocalDateTime getLastUpdated() {
        return lastUpdated;
    }

    public void setLastUpdated(LocalDateTime lastUpdated) {
        this.lastUpdated = lastUpdated;
    }

//    public ProductCategory getCategory() {
//        return category;
//    }
//
//    public void setCategory(ProductCategory category) {
//        this.category = category;
//    }

    @Override
    public String toString() {
        return "Product{" +
                "id=" + id +
                ", sku='" + sku + '\'' +
                ", name='" + name + '\'' +
                ", description='" + description + '\'' +
                ", price=" + price +
                ", imageUrl='" + imageUrl + '\'' +
                ", active=" + active +
                ", dateCreated=" + dateCreated +
                ", lastUpdated=" + lastUpdated +
               // ", category=" + category +
                '}';
    }
}
```