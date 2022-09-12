Welcome to the Rss2Email wiki!

## Getting Started

- [Setting up the emails](https://github.com/AntoniosBarotsis/Rss2Email/wiki/Setting-up-the-emails)
- [Running the Code](https://github.com/AntoniosBarotsis/Rss2Email/wiki/Running-the-Code)

## Deploying

### Building from Source

You have a few options as to how to deploy this project. While you can compile it from source into an executable and run the executable on your VPS, this is not an option for everyone even though this would probably be the easiest solution.

An alternative is doing *exactly that* but with the extra overhead of building a docker image! Don't worry too much about the image size however as that should be around 10MB in the end thanks to [this](https://tms-dev-blog.com/lean-docker-image-for-rust-backend/) great post on optimizing Rust docker containers.

#### ⚠ IMPORTANT ⚠

If you are planning on building the docker image for use outside of [AWS Lambda](https://aws.amazon.com/lambda/) then open the Dockerfile and change these lines

```Dockerfile
# FROM
ARG compile_flag="--features aws-lambda"
# ARG compile_flag=""

# TO
# ARG compile_flag="--features aws-lambda"
ARG compile_flag=""
```

This will make sure to compile the project without all the stuff needed to run on AWS Lambda. The reason why this is the default is simply that I am hosting it on Lambda myself so it is convenient.

### AWS

And lastly, I have used Rust's conditional compilation with features to add the necessary boilerplate to run this as an AWS Lambda Function. This is what I am currently using myself. To build/run the code locally including the Lambda stuff just include `--features "aws-lambda"` to your cargo command.

I used the [lambda_runtime](https://docs.rs/lambda_runtime/latest/lambda_runtime/index.html) crate but I personally ended up making use of the Dockerfile present in the repo instead of using their way of packaging the app. Check out [cargo lambda](https://www.cargo-lambda.info/guide/getting-started.html) for information on how to test the project locally.
