.PHONY: up down ps logs clean gitlab jenkins elk monitor help

help:
	@echo "Usage: make [target]"
	@echo ""
	@echo "Targets:"
	@echo "  up        Start all services (using 'all' profile)"
	@echo "  down      Stop all services"
	@echo "  ps        List containers"
	@echo "  logs      Follow logs"
	@echo ""
	@echo "Module specifics:"
	@echo "  gitlab    Start GitLab module"
	@echo "  jenkins   Start Jenkins module"
	@echo "  elk       Start ELK module"
	@echo "  monitor   Start Monitoring module"
	@echo ""
	@echo "Cleanup:"
	@echo "  clean     Stop and remove all volumes"

up:
	docker-compose --profile all up -d

down:
	docker-compose --profile all down

ps:
	docker-compose --profile all ps

logs:
	docker-compose --profile all logs -f

gitlab:
	docker-compose --profile gitlab up -d

jenkins:
	docker-compose --profile jenkins up -d

elk:
	docker-compose --profile elk up -d

monitor:
	docker-compose --profile monitor up -d

clean:
	docker-compose --profile all down -v
