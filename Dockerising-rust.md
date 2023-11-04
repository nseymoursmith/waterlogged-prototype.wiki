
KN 04/11/23 see [here](https://github.com/nseymoursmith/waterlogged-prototype/tree/main/dockerised-rust-api) - my take on the below, with examples / README
---

My first attempt to dockerize rust went thusly:

```dockerfile
# 1. This tells docker to use the Rust official image
FROM rust:1.73

# 2. Copy the files in your machine to the Docker image
COPY ./ ./

# 3. Build the binary, default debug for quicker build
RUN cargo build

# Run the debug binary
CMD ["./target/debug/rust-api"]

```

This is deliberately as simple as possible, circumventing the normal stuff people do with rust docker files, which is to create separate build and run sections (to deal with extremely long build times that rust is famous for).

It's built using:

```bash
docker build -t rust-api .
```

To create an image called `rust-api`. This works fine.

Then run using:

```bash
docker run -p 7878:7878 --rm --name rust-api1 rust-api
```

to create a container named rust-api1 mapping the api port to the same port on the local machine.

However the run didn't work for some reason and I can't tell why. The system just seems to hang without outputting any errors and I haven't be able to debug further yet.

It's probably got something to do with not separating out the build and run sections to be honest.
