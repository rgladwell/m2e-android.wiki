The is the developer's guide for hacking the *m2e-android* connector.

## Code

Code should be formatted using the built-in Eclipse formatter.

## Principles

When developing please follow the below design principles:

1. POM takes precedence: configuration in the Maven POM should always take precedence over Eclipse/ADT configuration settings except where ADT does not allow modifications (for example, the location of the "gen" folder cannot be changed in the ADT). These IDE settings should be updated during project configuration to match as closely as possible with configurations in the POM.
