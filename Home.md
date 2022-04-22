This repository is a [Giter8](http://www.foundweekends.org/giter8/) template to make building frontend services on the
[HMRC Multichannel Digital Tax Platform](https://hmrc.github.io) (MDTP) easier.

If you're thinking of using this scaffold to create a new service, or have any questions about it, please get in touch - drop us a line in our [Slack channel](https://hmrcdigital.slack.com/archives/team-scaffolders) (requires an HMRC slack account).

# Prerequisites 

* [SBT](https://www.scala-sbt.org/) version 0.13.13 or later installed
* [mongoDB](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-os-x/) running locally on port `27017`

# What is it?

This repository is a template that generates a Scala Play! frontend service ready for use on the MDTP.  It brings in all of the core libraries you need, and includes some useful components, patterns and scaffolds to make solving common problems easier.

In particular, it makes it extremely quick and easy to create one-question-per-page user journeys, caching the user's answers as they go.

# What it isn't

It isn't a framework or a forms engine. It just gives you a plain old Scala microservice which you can develop, iterate and change as you like.  While you'll get the most benefit by using the patterns and scaffolds as-is, you aren't tied in to them; you're free to use or ignore them as you choose.

It also doesn't try to solve _every_ problem.  It takes a lot of the grunt work out of creating screens, and makes it easy to wire them together into journeys; but you'll still need to do the wiring up, and of course handle any interactions with other microservices etc. that you need.

# Contributing

If you’ve spotted an issue or thought of a feature that you’d like to contribute to the scaffold, please take a few minutes to review our [contribution process and guidelines](CONTRIBUTING.md) before you submit your request.

# License

This code is open source software licensed under the Apache 2.0 License.