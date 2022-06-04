## config.yaml

All settings of the server are defined in this yaml file.

| Property    | Type             | Description                                                                                                          |
|-------------|------------------|----------------------------------------------------------------------------------------------------------------------|
| `hostname`  | `string`         | Which IP or hostname the server should listen to                                                                     |
| `port`      | `uint`           | Whitch port the server should listen so                                                                              |
| `basepath`  | `string`         | What basepath should be added to the endpoints                                                                       |
| `debug`     | `boolean`        | Debug mode                                                                                                           |
| `timezone`  | `string`         | Time zone of the server. See [Valid time zones](https://github.com/Frank-Mayer/days-without-failure/wiki/Time-Zones) |
| `endpoints` | `List<[Endpoint](https://github.com/Frank-Mayer/days-without-failure/wiki/Endpoint)>` | List of all build servers, available as an endpoint. See [Endpoints](https://github.com/Frank-Mayer/days-without-failure/wiki/Endpoint).                                                       |

