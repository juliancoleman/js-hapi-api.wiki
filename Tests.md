This page outlines how tests are written

# Directory structure

The two primary directories I test are `controllers` and `lib`, considering this is where the bulk of the API lives. So, in my `test/` directory, I have a `boot`, `helpers`, and, you guessed it, `controllers/` and `lib/`. In controllers, I explicitly write tests to verify the integrity of _that endpoint_ and _that endpoint alone_. I verify to make sure that it can be hit, and if not, I make sure to `describe` a test as to what will break that endpoint in a `lib/` test.

Inside the `lib/` directory, we follow a similar format to the way _validator directories are structured_, and a `service` test file exists in each. The key here is that I ONLY want to test the method called by the controller's `handler`, not the entire service itself. So, I have abstracted each endpoint verb to only test a specific method on the service. I also test to make sure the validator is working, and to make sure that _each individual field_ of the validator is working as expected: if it is a required field, it should make sure; if it accepts only limited ranges of choices, it should make sure of that as well; if it does not accept unknown keys, it should again make sure of that.

One of the cool things about these tests are the abstraction. One test file does exactly what it says it will do. Nothing more, nothing less. So, be sure to take a look at some of the other tests that are written to give you an idea on how to abstract your tests.