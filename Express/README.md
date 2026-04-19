# Express Notes and Mini Demo

This folder contains concise Express.js notes and a runnable mini project used to practice routing, request/response handling, and basic module structure.

## Included Demo

`tryExpress/` is a lightweight Express app that:

- boots an HTTP server on port `8080`
- redirects `/` to `/movies`
- exposes `/movies` data using a router-based module

## Run the Demo

```bash
cd tryExpress
npm install
npm start
```

Server URL: `http://localhost:8080`

## Learning Focus

- Route composition with `express.Router()`
- Splitting handlers into dedicated modules (`movie/controller.js`)
- Understanding request/response helper methods

## Backend Patterns Practiced

- route-level module decomposition
- controller abstraction for domain data access
- HTTP lifecycle observation through request metadata

## Visual References

### Express Request Methods

![express_Req_methods 1](./express_Req_methods1.png)
![express_Req_methods 2](./express_Req_methods2.png)

### Express Response Methods

![express_Res_methods 1](./express_Res_methods1.png)
![express_Res_methods 2](./express_Res_methods2.png)

### Dynamic Routing Illustration

![dynamic_routing_inside_express](./dynamic_routing_inside_express.png)




