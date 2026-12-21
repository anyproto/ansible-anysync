# Docker test stand for the playbook, see tests/README.md
ROOT      := $(abspath $(dir $(lastword $(MAKEFILE_LIST)))/..)
TESTS     := $(ROOT)/tests
COMPOSE   := docker compose -f $(TESTS)/docker-compose.yml
PLAYBOOK  := ANSIBLE_HOST_KEY_CHECKING=false ansible-playbook -i $(TESTS)/inventory.ini -e @$(TESTS)/vars.yml
LOG       := $(TESTS)/.idempotence.log

.PHONY: test up prepare deploy idempotence verify down clean

## full cycle: create containers, deploy, re-deploy without changes, verify
test: up prepare deploy idempotence verify

## create/start the containers
up:
	$(COMPOSE) up -d

## install python3 into the containers
prepare:
	$(PLAYBOOK) $(TESTS)/prepare.yml

## run the playbook (pass extra args with ARGS="--tags redis")
deploy:
	cd $(ROOT) && $(PLAYBOOK) any-sync.yml $(ARGS)

## second run must not change anything
idempotence:
	cd $(ROOT) && $(PLAYBOOK) any-sync.yml | tee $(LOG)
	@if grep -qE 'changed=[1-9]' $(LOG); then echo 'Idempotence test: FAILED'; exit 1; fi
	@echo 'Idempotence test: OK'

## functional checks of the deployed stack
verify:
	$(PLAYBOOK) $(TESTS)/verify.yml

## remove the containers and their data
down:
	$(COMPOSE) down -v

clean: down
	rm -f $(LOG)
