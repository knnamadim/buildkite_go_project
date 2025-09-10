# buildkite_go_project

## Task
The goal is to create a simple three-step pipeline that does the following:

1. Builds the example Golang project inside a Docker container, and uploads the resulting program as an artifact to Buildkite.
   - Buildkite’s Docker plugin can be used to run the build inside a container.
   - The `golang:1.18.0` Docker image can be used to perform the build.  
3. Blocks the build with a `block` step, so that the user can enter their name.
   - Use Buildkite’s metadata capabilities to pass data from the block step to the final command step (see docs for more info).
   - Use Buildkite’s built-in artifact store to pass binaries between steps (see docs for more info). 
5. Downloads the artifact generated in the first step, and then executes the compiled program with the user’s input as an argument (e.g. `./hello/hello {your name}`).


### Success Criteria
- In the third step of the build, you will see the string: printed in the job logs. 🎉🎉🎉

