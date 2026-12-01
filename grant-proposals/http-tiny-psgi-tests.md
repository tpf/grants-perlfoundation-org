# Test HTTP::Tiny clients against PSGI applications

## Applicant

[sqa2022](https://github.com/sqa2022)

## What this would let a module author do

A CPAN module makes an HTTP request, decodes the response and handles an error status. Its author wants to test those decisions with a small PSGI application in the same process. With `Plack::Test`, the test can send an `HTTP::Request` directly to the application. That exercises the server. The missing step for the client test is running the module's own `HTTP::Tiny` call, including the headers and request body it actually generates, through the same application. The Foundation lists this adapter among its [CPAN grant ideas](https://grants.perlfoundation.org/#psgi-protocol-for-httptiny).

I propose a small test library that binds a local PSGI application to an `HTTP::Tiny` client for the duration of a test. A module author could then check what their client actually sends, and how it handles a successful response or an HTTP error, without running a web server in CI.

## Starting point

CPAN.pm itself provides a working example. Its `CPAN::HTTP::Client` constructs its own `HTTP::Tiny`. I ran its unchanged `mirror` method twice against an in-process PSGI application. The first request received a 200 and wrote the binary response to a temporary file. The second sent `If-Modified-Since`, received a 304 and left the bytes intact. Neither request opened a socket.

A separate control intercepts the connection that an ordinary HTTP::Tiny binary POST attempts with only `Plack::Test` present. It returns 599. With the scoped adapter the same call returns 201, preserving a NUL, `0xFF` and CRLF. All 47 checks passed on Windows with Plack 1.0057 against each of HTTP::Tiny 0.092 and 0.096. The suite also exercises 303 redirects, repeated response headers and restoration of a pre-existing client. [Prototype, tests and reproduction instructions](https://github.com/sqa2022/http-tiny-psgi-lab)

The prototype uses a private client method to preserve HTTP::Tiny's own request path. During the grant I would review the trade-offs with maintainers, constrain which origins tests can intercept, and run the proposed compatibility matrix. The existing sample buffers bodies in memory. The release documentation would state which response patterns can be reproduced faithfully.

## Deliverables and acceptance

1. A Perl distribution with a scoped test entry point, a documented request-to-PSGI mapping, and the response hash an `HTTP::Tiny` caller expects. The scope must be restored after an application exception. An unexpected destination in an offline test must fail locally.
2. A conformance suite covering method, path and query, headers, request bytes, status and response bytes. Include empty responses, repeated headers, two independent application scopes and a failing app. Exercise representative calling code on both Windows and Linux. Record which features of `HTTP::Tiny` the adapter supports, including how it handles redirects and streaming.
3. A short guide showing the same client tested against a successful response and a service error, with a comparison to sending a request through `Plack::Test` directly. Provide the source, a release-ready distribution and a clean-install command that a grant manager can use to run the complete test suite offline after installing its dependencies.

## Schedule and budget

I request **USD 1,500**, payable on acceptance. I estimate 30 hours over four weeks after approval. The first week covers interface review and the PSGI mapping. The next two weeks cover conformance and platform differences. The final week covers the distribution, examples and an acceptance report with reproducible commands. Progress and test results would be public throughout the project.

## Relevant work

I maintain a small tool for comparing test reports across CI runs and distinguishing changed outcomes from a retry that passed. I also contributed a regression test for a background worker that could recreate a deleted record. Both include runnable examples of the behavior being tested. [JUnit History](https://github.com/sqa2022/junit-history) · [Worker regression test](https://github.com/duplxey/django-website-screenshots/pull/1)
