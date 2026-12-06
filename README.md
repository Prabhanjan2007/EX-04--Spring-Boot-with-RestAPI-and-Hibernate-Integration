# EXPERIMENT 4

## Title
Spring Boot with REST API and Hibernate Integration

## Aim
To develop a Spring Boot application to store and retrieve data from a Movies database using Object Relational Mapping (ORM) with Hibernate and expose it through REST APIs.

## Software Requirements
- Java JDK 17
- IntelliJ IDEA
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL Server
- MySQL Workbench
- Postman
- Maven

## Algorithm

1. Create a Spring Boot project with Spring Web, Spring Data JPA, and MySQL Driver dependencies.
2. Create a database named `movie_db` in MySQL.
3. Configure the database connection in `application.properties`.
4. Create a Movie entity with fields such as id, title, genre, year, and rating.
5. Create a MovieRepository interface extending JpaRepository.
6. Create a MovieController to define REST API endpoints for CRUD operations.
7. Run the Spring Boot application.
8. Test the REST APIs using Postman.
9. Verify the movie records in MySQL Workbench.

## Program Code

### 1. Database Creation

Open MySQL Workbench and execute:

```sql
CREATE DATABASE movie_db;
USE movie_db;
```

### 2. application.properties

Configure the database connection in `src/main/resources/application.properties`.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/movie_db
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

Replace `YOUR_MYSQL_PASSWORD` with your local MySQL password.

### 3. Movie.java

Create a Java class named `Movie.java`.

```java
package com.sgms.moviemvc;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.Setter;

@Entity
@Getter
@Setter
public class Movie {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;
    private String genre;
    private int year;
    private double rating;
}
```

### 4. MovieRepository.java

Create a package named `repository` and an interface named `MovieRepository.java`.

```java
package com.sgms.moviemvc;

import com.sgms.moviemvc.Movie;
import org.springframework.data.jpa.repository.JpaRepository;

public interface MovieRepository extends JpaRepository<Movie, Long> {
}
```

### 5. MovieController.java

Create a package named `controller` and a Java class named `MovieController.java`.

```
package com.sgms.moviemvc;

import com.sgms.moviemvc.MovieRepository;
import com.sgms.moviemvc.Movie;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/movies")
public class MovieController {

    @Autowired
    private MovieRepository repo;

    // GET ALL MOVIES
    @GetMapping
    public List<Movie> getAllMovies() {
        return repo.findAll();
    }

    // GET MOVIE BY ID
    @GetMapping("/{id}")
    public ResponseEntity<Movie> getMovieById(@PathVariable Long id) {
        return repo.findById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }

    // ADD MOVIE
    @PostMapping
    public Movie addMovie(@RequestBody Movie movie) {
        return repo.save(movie);
    }

    // UPDATE MOVIE
    @PutMapping("/{id}")
    public ResponseEntity<Movie> updateMovie(
            @PathVariable Long id,
            @RequestBody Movie movieDetails) {

        return repo.findById(id).map(movie -> {
            movie.setTitle(movieDetails.getTitle());
            movie.setGenre(movieDetails.getGenre());
            movie.setYear(movieDetails.getYear());
            movie.setRating(movieDetails.getRating());

            return ResponseEntity.ok(repo.save(movie));

        }).orElse(ResponseEntity.notFound().build());
    }

    // DELETE MOVIE
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteMovie(@PathVariable Long id) {

        return repo.findById(id).map(movie -> {
            repo.delete(movie);
            return ResponseEntity.ok().<Void>build();

        }).orElse(ResponseEntity.notFound().build());
    }
}

```

## Execution Procedure

### Step 1: Create the Spring Boot Project

1. Open IntelliJ IDEA.
2. Create a new Spring Boot project named `movie-crud`.
3. Select Maven and Java 17.
4. Add Spring Web, Spring Data JPA, and MySQL Driver dependencies.
5. Generate and open the project.

### Step 2: Configure the Database

1. Open MySQL Workbench.
2. Create the database `movie_db`.
3. Configure the MySQL connection in `application.properties`.
4. Reload Maven dependencies if required.

### Step 3: Create Java Packages and Classes

Inside `com.example.demo`, create:
- `model` – contains `Movie.java`.
- `repository` – contains `MovieRepository.java`.
- `controller` – contains `MovieController.java`.

### Step 4: Run the Application

1. Open the main Spring Boot application class.
2. Click the Run button.
3. Check the console for successful application startup.
4. Hibernate automatically creates the movie table in MySQL.

### Step 5: Test REST APIs Using Postman

**1. Add a Movie**

- Method: POST
- URL: `http://localhost:8080/movies`
- Body → raw → JSON:


```json
{
    "title": "FIGHT CLUB",
    "genre": "ACTION-CRIME",
    "year": 1999,
    "rating": 8.8
}
```

<img width="1920" height="1020" alt="Screenshot 2026-12-06 223741" src="https://github.com/user-attachments/assets/171d3981-855b-49e0-b878-3a394ca435d7" />


**2. Retrieve All Movies**

- Method: GET
- URL: `http://localhost:8080/movies`

<img width="1920" height="1020" alt="Screenshot 2026-12-06 224015" src="https://github.com/user-attachments/assets/a261f9db-1ccb-4ca2-88b3-6092cbb1a0c5" />



**3. Retrieve Movie by ID**

- Method: GET
- URL: `http://localhost:8080/movies/1`

<img width="1920" height="1020" alt="Screenshot 2026-12-06 223818" src="https://github.com/user-attachments/assets/34cc7492-b328-45a7-b49e-76492ee37101" />


**4. Update Movie Details**

- Method: PUT
- URL: `http://localhost:8080/movies/1`
- Body → raw → JSON:

```json
{
    "title": "Interstellar",
    "genre": "Sci-Fi",
    "year": 2014,
    "rating": 9.0
}
```

<img width="1920" height="1020" alt="Screenshot 2026-12-06 225601" src="https://github.com/user-attachments/assets/1fa17370-74f8-4292-9625-f275b0fd58d1" />



**5. Delete a Movie**

- Method: DELETE
- URL: `http://localhost:8080/movies/1`


<img width="1920" height="1020" alt="Screenshot 2026-12-06 225413" src="https://github.com/user-attachments/assets/8aa663c4-f576-490a-b6b0-6086c9e0f772" />



## Database Verification

Open MySQL Workbench and execute:

```sql
USE movie_db;
SELECT * FROM movie;
```

<img width="1920" height="1020" alt="Screenshot 2026-12-06 225936" src="https://github.com/user-attachments/assets/ae78cd14-47d2-4252-b996-646f1b0fd1fb" />



The movie records stored in the database can be viewed.

## Result

Thus, a Spring Boot application was successfully developed to store and retrieve movie details using Hibernate ORM and MySQL. REST APIs were implemented to perform Create, Read, Update, and Delete operations, and the application was tested using Postman.
