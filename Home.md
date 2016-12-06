Welcome to the spring-batch-dashboard wiki!

# REST Services

## HAL Browser
* Explore all services
[http://localhost:12080/api](http://localhost:12080/api)

## Job instances
* Get all job instances
`GET /api/jobInstances{?page,size,sort} HTTP/1.1`

* Get a job instance by id
`GET /api/jobInstances/{id} HTTP/1.1`

## Backbone client
Run com.est.batch.dashboard.app.BackboneDashboardApplication and go to localhost:13080/#jobs