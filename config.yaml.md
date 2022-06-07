All settings of the server are defined in this yaml file.

| Property    | Type             | Description                                                                                                          |
|-------------|------------------|----------------------------------------------------------------------------------------------------------------------|
| `hostname`  | `string`         | Which IP or hostname the server should listen to                                                                     |
| `port`      | `uint`           | Whitch port the server should listen so                                                                              |
| `basepath`  | `string`         | What basepath should be added to the endpoints                                                                       |
| `debug`     | `boolean`        | Debug mode                                                                                                           |
| `endpoints` | `List<Endpoint>` | List of all build servers, available as an endpoint. See [Endpoints](https://github.com/Frank-Mayer/days-without-failure/wiki/Endpoint).                                                       |
