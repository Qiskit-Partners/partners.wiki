# Qiskit Partners requirements

## Location

All Partner plugins for Qiskit shall be located in the Qiskit Partners organization on GitHub.

## Administration

In order to better streamline the integration, testing, and validation processes, all Partner repositories will be jointly administered by the Partner and IBM Quantum.  There shall be at least one administrator from both organizations. Partners will be evaluated on an annual basis to ensure they meet the requirements of membership in the Qiskit Partner program.  
Partners working with IBM will make good faith efforts to maintain compatibility with latest version of Qiskit.

## Documentation

Documentation is a critical resource for enabling users to correctly and efficiently use a specific piece of quantum hardware or software.  As such, having in-depth documentation is at the very heart of what it means to be a Qiskit Partner.  To this end, every Qiskit Partner must have documentation that follows the below requirements:

- Indicates how to install the provider software, and/or software needed to access quantum hardware, if any
- Tutorials and/or user guides that demonstrate the feature set of the software, and how it integrates into the Qiskit, e.g. usage of the transpiler to convert to the native system gate set.
- Examples and tutorials must be tested for compatibility and faithful execution
- Link to any supported backends and their connectivity/topology
- With calibration/noise model, show how to simulate with Qiskit Aer or provider’s simulator
- There should be a complete set of API documentation for user facing functionality, with documentation following the Google-style of docstrings.

## Code

### Code standards

- Code for integrating with Qiskit must be open source, and licensed equivalently to Apache 2.0, e.g. MIT, BSD, etc. GPL and LGPL licenses cannot be used.
- Continuous Integration testing:
  - Code must be under some form of continuous integration testing
  - Unit testing should include testing against a mock device API
  - Tests should ensure that API handles responses correctly, e.g. testing using a API-based simulator
- Code documentation and styling:
  - Code must be documented using Google-style docstrings
  - Code must follow PEP8 style guidelines, e.g. there must be tests that check for lint and style errors
  - There must be a set of release notes corresponding to each release of the package once it becomes a Partner
- Compatibility:
  - The Partner code should be kept up to date with Qiskit
  - Code must follow standard Qiskit deprecation guidelines: https://qiskit.org/documentation/contributing_to_qiskit.html#deprecation-policy

## Expanding the Qiskit ecosystem

The Qiskit ecosystem is only as strong as the commitment from its developers, users, and Partners.  To this end, it is expected that Partners maintain an active role in the development of Qiskit and the community as a whole.  Such contributions could include code contributions for better compilation strategies for the Partners quantum system, Qiskit tutorials, active engagement in the Qiskit Community Slack channel, etc.