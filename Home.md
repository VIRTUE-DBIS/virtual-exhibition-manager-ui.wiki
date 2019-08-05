Welcome to the virtual-exhibition-manager-ui wiki!


## Setup VREM and VREMui Quick Guide

Assuming you already know how to operate [VREM](https://github.com/dbisUnibas/virtual-exhibition-manager) and a default VREM is running on its default port `4567`, you **only** have to change the [REST endpoint's address](https://github.com/sauterl/virtual-exhibition-manager-ui/blob/master/src/app/services/http/restful.service.ts#L12).

For instance, when running VREM locally, this would probably look as follows:

```
[...]
export class RestfulService {
    /** URL to the RESTful endpoint. */
    private _endpoint: string = 'http://localhost:4567/';

[...]
```

Otherwise replace `localhost` with your endpoint