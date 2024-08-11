A basic CRUD.\
The [controller](https://github.com/Vikcoc/basic-article-api/blob/main/basic-article-api/ArticleHandling/ArticleHandlingController.cs) showcases the minimal API approach for regular scenarios:
* Endpoint mapping
* Endpoint authorization
* Data model validation
It is also the place where It showcases the usefulness of interfaces in dependency injection, as it can easily switch between repo implementations.

# Endpoint mapping
.Net moves closer to other programming languages by providing a slim approach to add functionality to an API.\
It replaces the boilerplate code of creating classes and annotations with the slimmer mapping of a delegate to a route.\
`endpoints.MapPost("api/auth/google", ProcessGoogleTokenAsync);`

# Endpoint authorization
As the function is not declared in a class anymore modifiers to the endpoint must now also be added through code.\
`endpoints.MapGet("api/articles", GetArticles)
    .RequireAuthorization(p => p.RequireClaim(ArticleApplicationAuthConstants.PermissionSet, ArticleApplicationAuthConstants.PermissionSetReader));`

# Data model validation
Since we are not implementing a base `Controller` class anymore, we cannot rely on the infrastructure it provided for data validation.\
Thus another delegate is born to perform [filtering](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/min-api-filters?view=aspnetcore-8.0#validate-an-object-with-a-filter).\
`endpoints.MapPut("api/articles/{id}", UpdateArticle)
    .AddEndpointFilter(ValidateArticle)
    .RequireAuthorization(p => p.RequireClaim(ArticleApplicationAuthConstants.PermissionSet, ArticleApplicationAuthConstants.PermissionSetAdmin));`
