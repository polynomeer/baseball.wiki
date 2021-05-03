# API Document

## Overview

- [API Document by Notion](https://www.notion.so/API-5cc7f34c1906442b82f9f890ae53197c)

## Main API

### Main Read

- Description : 메인 화면을 표시
- Request

```http
GET /main
```

- Response

```json

```

---

## Game API

### Game Read

- Description : 

- Request

```http
GET /games/{game_id}
```

- Response

```json

```

- History의 create는 서버에서 모든 api가 호출될 때 마다 호출되도록 구현
- History의 update/delete는 불가능하도록 구현
---

## References

### REST API design with Spring
- https://spring.io/guides/gs/rest-service/
- https://spring.io/guides/tutorials/rest/

### RESTful URL design
- https://restfulapi.net/resource-naming/
- https://digitalbourgeois.tistory.com/54
- https://sanghaklee.tistory.com/57
- https://apiguide.readthedocs.io/en/latest/build_and_publish/use_RESTful_urls.html

### API Documentation
- https://learning.postman.com/docs/publishing-your-api/documenting-your-api/
- https://swagger.io/resources/articles/documenting-apis-with-swagger/
- https://stripe.com/docs/api/expanding_objects