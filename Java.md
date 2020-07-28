# Javaの書き方メモ

***

## LocalDateTimeの型変換

Date → LocalDateTime

```java
Date date = new Date();
LocalDateTime localDateTime = LocalDateTime.ofInstant(date.toInstant(), ZoneId.systemDefault());
```

LocalDateTime → Date

```java
LocalDateTime localDateTime = LocalDateTime.now();
ZonedDateTime zonedDateTime = ZonedDateTime.of(localDateTime, ZoneId.systemDefault());
Date date = Date.from(zonedDateTime.toInstant());
```

String → LocalDateTime

```java
String string = "2020/04/01 12:00:00";
LocalDateTime localDateTime = LocalDateTime.parse(string, DateTimeFormatter.ofPattern("yyyy/MM/dd HH:mm:ss"));
```

LocalDateTime → String

```java
LocalDateTime localDateTime = LocalDateTime.now();
String string = DateTimeFormatter.ofPattern("yyyy/MM/dd HH:mm:ss").format(localDateTime);
```
