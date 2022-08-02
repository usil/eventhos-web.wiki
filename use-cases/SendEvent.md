# Send an event from a producer to a consumer system

In this video it will be shown how to conduce this use case.

:video_camera: [video](https://drive.google.com/file/d/1lze2IM0vK02MErlbm7W7lntMcFI8txxA/view?usp=sharing)

## received_event

received_request encr
```
{
          headers: req.headers,
          query: req.query,
          body: req.body,
          method: req.method,
          url: req.protocol + '://' + req.get('host') + req.originalUrl,
        }
```