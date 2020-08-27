# Something weird happened and now my pipenv is broken?!
This can happen for different reasons, an update of the Python used in this very Environment is the most common for us.
The fastest way to deal with it, is to reinitialize the Environment like so:
1. Remove the broken environment
`pipenv rm`

2. Initialize a new environment
`pipenv sync --dev` 