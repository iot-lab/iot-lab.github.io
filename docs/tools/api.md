---
title: API
group: tools
description: This documentation shows you how to get access to the IoT-LAB REST API and invoke the API methods using HTTP requests. Many of IoT-LAB testbed features are available through the API. For example this API lets you manage your experiment lifecycle and interaction with nodes like power supply management or flashing a firmware 
---

## Access

You need an account on IoT-LAB testbed. Authenticate your requests with a personal token in the `Authorization: Bearer <token>` header; HTTP Basic Authentication with your credentials (login/password) is still accepted during the transition. See [Authentication]({{ '/docs/getting-started/authentication' | relative_url }}).

The main endpoint of the REST API is [https://www.iot-lab.info/api](https://www.iot-lab.info/api)

## Methods

We provide a documentation generated from the Swagger API design tool. It's ordered by main endpoints like experiments, nodes, sites or users. You can visualize and interact with the API’s resources directly from the documentation. This official documentation may be consulted here [https://api.iot-lab.info](https://api.iot-lab.info)

## Clients

IoT-LAB testbed provides two default API clients with the testbed Webportal and the CLI command-line tools. These clients are open-source and your are welcome to contribute and improve them:

* Testbed Webportal: [https://github.com/iot-lab/testbed-webportal](https://github.com/iot-lab/testbed-webportal)
* CLI tools: [https://github.com/iot-lab/cli-tools](https://github.com/iot-lab/cli-tools) 