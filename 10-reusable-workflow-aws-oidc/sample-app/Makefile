# Targets called by the reusable workflow ci.yml. Variables come from the command line:
#   make docker-build component=cart registry=<registry> tag=<sha>
component ?= cart
registry  ?= local
tag       ?= dev
image      = $(registry)/roboshop-$(component):$(tag)

.PHONY: docker-build docker-scan docker-push

docker-build:
	docker build -t $(image) .

# Fail the job on HIGH or CRITICAL problems that have a fix.
docker-scan:
	trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 $(image)

docker-push:
	docker push $(image)
