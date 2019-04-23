# Unit testing

Tests are runned by [Travis](https://github.com/isogeo/isogeo-api-py-minsdk/blob/master/.travis.yml) and [Azure DevOps Pipelines](https://github.com/isogeo/isogeo-api-py-minsdk/blob/master/azure-pipelines.yml) but it's still possible to run it locally.

## Setting up test environment

### Environment variables

Tests use real API connection settings, which are expected to be stored as environment variables, using system or the `dev.env`file.

Use the `test+admin@isogeo.fr` account to perform tests and development about user API methods.

To change environment vars in CI:

- [Travis](https://travis-ci.org/isogeo/isogeo-api-py-minsdk/settings)
- [Azure DevOps](https://dev.azure.com/isogeo/Python%20SDK/_apps/hub/ms.vss-ciworkflow.build-ci-hub?_a=edit-build-definition&id=3&view=Tab_Variables)

### Launch tests

On Windows, using the [included Powershell script](https://github.com/isogeo/isogeo-api-py-minsdk/blob/master/tool_test_coverage.ps1):

```powershell
.\tool_test_coverage.ps1
```

Or inside the virtual environment and from the repository root:

```powershell
# using unittest
python -m unittest discover
# using pytest
pytest --doctest-modules --junitxml=junit/test-results.xml --cov=com --cov-report=xml --cov-report=html --cov-append tests
```
