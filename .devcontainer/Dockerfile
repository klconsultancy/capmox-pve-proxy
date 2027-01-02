# The tools CI uses, at the same versions: Go from go.mod, golangci-lint from ci.yml.
FROM golangci/golangci-lint:v2.16.0@sha256:8e228091f8898f4c47250baee41ec2a45efe3a4e8d34872a3d041b05ce86ff93 AS lint

FROM golang:1.27@sha256:3e9fdd830830e9c6005d172aefd8a14aa1fd193c9975c6cb244b7810173f6d1a
COPY --from=lint /usr/bin/golangci-lint /usr/local/bin/golangci-lint
