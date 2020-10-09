# Adding an Endpoint
To add an endpoint you must do the following:
- Navigate to biit_server\app.py
- In app.py there are good examples of routes like account
- EXAMPLE:

`    @app.route("/account", methods=["POST", "GET", "PUT", "DELETE"])`

    `def account_route():`

        `if request.method == "POST":`
            `return account_post(request)`

        `elif request.method == "GET":`
            `return account_get(request)`

        `elif request.method == "PUT":`
            `return account_put(request)`

        `elif request.method == "DELETE":`
            `return account_delete(request)`

- app.route handles the routing for the /account endpoint and has four types of HTTP methods
- Each one is sent to a different handler in account_handler
- Each handler handles the data on its own and are unique per request