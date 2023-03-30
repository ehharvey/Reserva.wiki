1. Swagger CLI is part of the devcontainer, so rebuild if necessary
   * You can also just manually install it: ` npm install -g @apidevtools/swagger-cli`

1. Navigate to the directory where your OpenAPI YAML file is located.

1. Run the following command to validate the YAML file: `swagger-cli validate <file.yaml>`
   * Replace `<file.yaml>` with the name of your OpenAPI YAML file.
1. For example, if your YAML file is named openapi.yaml, the command would be: `swagger-cli validate openapi.yaml`
1. If the YAML file is valid, you will see the following message: `Valid!`
1. If the YAML file is invalid, you will see an error message indicating the problem(s) with the file.