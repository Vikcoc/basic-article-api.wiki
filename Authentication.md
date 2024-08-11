It is located in the [ArticleApplicationAuth](https://github.com/Vikcoc/basic-article-api/tree/main/basic-article-api/ArticleApplicationAuth) folder.\
The [controller](https://github.com/Vikcoc/basic-article-api/blob/main/basic-article-api/ArticleApplicationAuth/ArticleAuthController.cs) provides 2 methods:
1. Authenticate with Google
2. Generate a token

# 1. Authenticating with Google
Accepts a JWT token as a string, and validates that it is issued by google for this API.\
Then it extracts the email to generate a token from this application to be used further.

# 2. Generating token
Only in development mode.\
It is used to bypass identity validation.
