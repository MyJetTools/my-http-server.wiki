It's important to know - that my_http_server is using a Hyper framework to serve HTTP Server. By Design of Hyper framework - if we work with Body - we take an ownership of the internal structures of Hyper to optimize the performance. This makes not possible to read headers in runtime after we were reading Body in Reading Model Mode.

For instance, we have a model which reads field from body

```rust
#[derive(MyHttpInput)]
pub struct RefreshSessionTokenInputData {
    #[http_body(description:"Auth Login Token")]
    pub token: String,
}
```

That means if we wanted to read header at the moment of handling action
```rust
async fn handle_request(
    action: &RefreshSessionAction,
    input_data: RefreshSessionTokenInputData,
    ctx: &mut HttpContext,
) -> Result<HttpOkResult, HttpFailResult> {
    let header_value = ctx.request.get_header("MyHeader");

.....
}

```

 we would get an runtime panic error which tells us - 'Headers can no be read after reading body'.


For performance reason we are not caching request for every request and developer can pick the exact action to cache headers in ctx.request structure by marking at least one of the fields with 'cache_headers' parameter.


```rust
#[derive(MyHttpInput)]
pub struct RefreshSessionTokenInputData {
    #[http_body(name = "refreshToken", description = "Refresh token", cache_headers)]
    pub refresh_token: String,
}

```


 