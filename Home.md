Welcome to the Rss2Email wiki!

## Getting Started

- [Setting up the emails](https://github.com/AntoniosBarotsis/Rss2Email/wiki/Setting-up-the-emails)
- [Running the Code](https://github.com/AntoniosBarotsis/Rss2Email/wiki/Running-the-Code)

## Deploying

You have a few options as to how to deploy this project. While you can compile it from source into an executable and run the executable on your VPS, this is not an option for everyone even though this would probably be the easiest solution.

An alternative is doing *exactly that* but with the extra overhead of building a docker image! Don't worry too much about the image size however as that should be around 10mb in the end thanks to [this](https://tms-dev-blog.com/lean-docker-image-for-rust-backend/) great post on optimizing Rust docker containers.

And lastly, I have created a [separate branch](https://github.com/AntoniosBarotsis/Rss2Email/tree/aws-lambda) (which I will keep updated with the master branch) that adds the necessary boiler plate to run this as an AWS Lambda Function. This is what I am currently using myself. I split this into a separate branch because I did not want the boiler plate to prevent anyone from just cloning and running the repository as it is something I myself find annoying.