User processing of data is made through request handers. There are many [[builtin handlers]] but the real power is to be able to create your own.

## A custom handler implementation

A proper handler has the following signature:

`onion_connection_status handler(void *private_data, onion_request *request);`

But usually you will find it in this more friendly one (and fully compatible):

`int handler(hander_data *data, onion_request *request);`

A handler can decide based on data of the request to process the data or pass to the next. To pass to the next just return 0 or `OCS_NOT_PROCESSED`. If its not processed its passed to the next on this layer. alternatively it may decide to pass the request just to an internal layer, calling another handler.

If it decides to process it, it creates a `onion_response` object with `onion_response_new(request);`. This response must set the headers (`onion_response_set_header`), write them (`onion_response_write_headers`), write normal data (`onion_response_write`, `onion_response_write0` or `onion_response_printf`), and free it (`onion_response_free`). This free returns the keep alive status. You may or may not use it, but its strongly recomended to use it if you want your application to have a proper keep alive behaviour. So a full handler should be as:

```
int handler(void *nodata, onion_request *req){
 if (strcmp(onion_request_path(req),"index.html")!=0)
   return 0;
 onion_response *res=onion_request_new(req);
 onion_response_write_headers(res);

 onion_response_printf(res, "You are calling host %s", onion_request_get_header("Host"));
 return onion_response_free(res);
}
```

To use this handler, you need the handler object: `onion_handler_new((void*)handler, NULL, NULL)`.

Please check the examples for real world examples on how to use it.

