# User
```java
package net.javaguides.springdatajpacourse.entity;

import java.util.Collection;
import java.util.HashSet;
import java.util.Set;

import javax.persistence.CascadeType;
import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.FetchType;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.JoinTable;
import javax.persistence.ManyToMany;
import javax.persistence.Table;
import javax.persistence.UniqueConstraint;

import javax.persistence.JoinColumn;

@Entity
@Table(name =  "users", uniqueConstraints = @UniqueConstraint(columnNames = "email"))
public class User {

	@Id
	@GeneratedValue(strategy =  GenerationType.IDENTITY)
	private Long id;

	@Column(name = "first_name")
	private String firstName;

	@Column(name = "last_name")
	private String lastName;

	private String email;

	private String password;

	@ManyToMany(fetch = FetchType.EAGER, cascade = CascadeType.ALL)
	@JoinTable(
			name = "users_roles",
			joinColumns = @JoinColumn(
		            name = "user_id", referencedColumnName = "id"),
			inverseJoinColumns = @JoinColumn(
				            name = "role_id", referencedColumnName = "id"))

	private Set<Role> roles = new HashSet<>();

	public User() {

	}

	public User(String firstName, String lastName, String email, String password, Set<Role> roles) {
		super();
		this.firstName = firstName;
		this.lastName = lastName;
		this.email = email;
		this.password = password;
		this.roles = roles;
	}

	public Long getId() {
		return id;
	}

	public void setId(Long id) {
		this.id = id;
	}

	public String getFirstName() {
		return firstName;
	}

	public void setFirstName(String firstName) {
		this.firstName = firstName;
	}

	public String getLastName() {
		return lastName;
	}

	public void setLastName(String lastName) {
		this.lastName = lastName;
	}

	public String getEmail() {
		return email;
	}

	public void setEmail(String email) {
		this.email = email;
	}

	public String getPassword() {
		return password;
	}

	public void setPassword(String password) {
		this.password = password;
	}

	public Set<Role> getRoles() {
		return roles;
	}

	public void setRoles(Set<Role> roles) {
		this.roles = roles;
	}
}
```
# Role
```java
package net.javaguides.springdatajpacourse.entity;

import javax.persistence.*;
import java.util.HashSet;
import java.util.Set;

@Entity
@Table(name = "roles")
public class Role {

	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Long id;
	private String name;

	@ManyToMany(mappedBy = "roles", cascade = {
			CascadeType.PERSIST,
			CascadeType.REMOVE
	}, fetch = FetchType.EAGER)
	private Set<User> users = new HashSet<>();

	public Role() {

	}

	public Role(String name){
		this.name = name;
	}

	public Long getId() {
		return id;
	}

	public void setId(Long id) {
		this.id = id;
	}

	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}

	public Set<User> getUsers() {
		return users;
	}

	public void setUsers(Set<User> users) {
		this.users = users;
	}
}
```
# ManyToManyBidirectionalTest
```java
package net.javaguides.springdatajpacourse.repository;

import net.javaguides.springdatajpacourse.entity.Role;
import net.javaguides.springdatajpacourse.entity.User;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

import java.util.Set;

@SpringBootTest
public class ManyToManyBidirectionalTest {

    @Autowired
    private UserRepository userRepository;

    @Autowired
    private RoleRepository roleRepository;

    @Test
    void testSaveUser(){

        User user = new User();
        user.setFirstName("ramesh");
        user.setLastName("fadatare");
        user.setEmail("ramesh1234@gmail.com");
        user.setPassword("password");

        User admin = new User();
        admin.setFirstName("admin");
        admin.setLastName("admin");
        admin.setEmail("admin1234@gmail.com");
        admin.setPassword("admin");

        Role ROLE_ADMIN = new Role();
        ROLE_ADMIN.setName("ROLE_ADMIN");

        user.getRoles().add(ROLE_ADMIN);
        admin.getRoles().add(ROLE_ADMIN);

        ROLE_ADMIN.getUsers().add(user);
        ROLE_ADMIN.getUsers().add(admin);

//        Role ROLE_USER = new Role();
//        ROLE_USER.setName("ROLE_USER");

        //user.setRoles(Set.of(ROLE_ADMIN, ROLE_USER));

        roleRepository.save(ROLE_ADMIN);
    }

    @Test
    void testGetRole(){

       Role role = roleRepository.findById(5L).get();

        System.out.println(role.getName());

        role.getUsers().forEach((user -> {
            System.out.println(user.getFirstName() + " " + user.getLastName());
        }));

    }

    @Test
    void testDeleteRole(){

        Role role = roleRepository.findById(5L).get();

        roleRepository.delete(role);

    }
}
```
