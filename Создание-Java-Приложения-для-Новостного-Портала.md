В современном мире новостные порталы играют важную роль в информировании общества. Создание новостного портала может стать интересным проектом как для начинающих, так и для опытных разработчиков. В этой статье мы рассмотрим основные шаги по созданию простого новостного портала на языке Java, используясь Spring Boot и базой данных H2.

Шаг 1: Настройка Проекта

Для начала, создадим новый проект с использованием Spring Boot. Вы можете использовать Spring Initializr для генерации проекта. Убедитесь, что добавлены следующие зависимости:

- Spring Web
- Spring Data JPA
- H2 Database

После генерации проекта загрузите его в вашу любимую среду разработки (например, IntelliJ IDEA или Eclipse).

Шаг 2: Создание Модели Данных

Создадим простую модель (сущность) `Article`, которая будет представлять новостную статью. Для этого создадим класс `Article` в пакете `com.example.newsportal.model`.

```java
package com.example.newsportal.model;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;

@Entity
public class Article {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;
    private String content;
    private String author;

    // Конструкторы, геттеры и сеттеры

    public Article() {}

    public Article(String title, String content, String author) {
        this.title = title;
        this.content = content;
        this.author = author;
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getContent() {
        return content;
    }

    public void setContent(String content) {
        this.content = content;
    }

    public String getAuthor() {
        return author;
    }

    public void setAuthor(String author) {
        this.author = author;
    }
}
```

Шаг 3: Создание Репозитория

Теперь создадим интерфейс `ArticleRepository`, который будет использоваться для взаимодействия с базой данных. Добавим его в пакет `com.example.newsportal.repository`.

```java
package com.example.newsportal.repository;

import com.example.newsportal.model.Article;
import org.springframework.data.jpa.repository.JpaRepository;

public interface ArticleRepository extends JpaRepository<Article, Long> {
}
```

Шаг 4: Создание Сервиса

Далее, создадим класс `ArticleService`, который будет содержать бизнес-логику для работы со статьями.

```java
package com.example.newsportal.service;

import com.example.newsportal.model.Article;
import com.example.newsportal.repository.ArticleRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class ArticleService {

    @Autowired
    private ArticleRepository articleRepository;

    public List<Article> getAllArticles() {
        return articleRepository.findAll();
    }

    public Article getArticleById(Long id) {
        return articleRepository.findById(id).orElse(null);
    }

    public Article createArticle(Article article) {
        return articleRepository.save(article);
    }

    public void deleteArticle(Long id) {
        articleRepository.deleteById(id);
    }
}
```

Шаг 5: Создание Контроллера

Создадим контроллер `ArticleController` для обработки HTTP-запросов. Он будет отвечать за взаимодействие между клиентом и сервером.

```java
package com.example.newsportal.controller;

import com.example.newsportal.model.Article;
import com.example.newsportal.service.ArticleService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/articles")
public class ArticleController {

    @Autowired
    private ArticleService articleService;

    @GetMapping
    public List<Article> getAllArticles() {
        return articleService.getAllArticles();
    }

    @GetMapping("/{id}")
    public ResponseEntity<Article> getArticle(@PathVariable Long id) {
        Article article = articleService.getArticleById(id);
        return article != null ? ResponseEntity.ok(article) : ResponseEntity.notFound().build();
    }

    @PostMapping
    public ResponseEntity<Article> createArticle(@RequestBody Article article) {
        Article createdArticle = articleService.createArticle(article);
        return ResponseEntity.status(HttpStatus.CREATED).body(createdArticle);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteArticle(@PathVariable Long id) {
        articleService.deleteArticle(id);
        return ResponseEntity.noContent().build();
    }
}
```

Шаг 6: Настройка Базы Данных

В `application.properties` добавьте следующее:

```properties
spring.h2.console.enabled=true
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=password
spring.jpa.hibernate.ddl-auto=create-drop
```

Данная конфигурация включает встроенную базу данных H2 и включает консоль H2 для управления данными.

Шаг 7: Тестирование Приложения

Запустите ваше приложение и протестируйте его, используя инструменты, такие как Postman или cURL. Вы можете выполнять HTTP-запросы для создания, получения и удаления статей.

Примеры запросов:

1. Создание статьи:
   ```http
   POST /api/articles
   Content-Type: application/json

   {
       "title": "New Java Features",
       "content": "In this article, we discuss the new features in Java.",
       "author": "John Doe"
   }
   ```

2. Получение всех статей:
   ```http
   GET /api/articles
   ```

3. Удаление статьи:
   ```http
   DELETE /api/articles/{id}
   ```

Заключение

Мы прошли через основные этапы создания простого новостного портала на Java с использованием Spring Boot. Вы создали модель данных, репозиторий, сервис и контроллер для обработки запросов. Данный проект можно расширять, добавляя функции, такие как авторизация пользователей, комментирование статей и интеграция с внешними API для получения новостей. В конечном итоге, такой проект поможет вам углубить знания в разработке и получить ценный опыт в использовании технологий Java.