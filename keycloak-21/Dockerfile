# Keycloak 21.1.2 com os temas de login da Estatcamp
#
# Temas (pasta themes/):
#   estat-base    layout e CSS compartilhados (não selecionar nos realms)
#   demandaction  Demand Action
#   actionstat    Action Stat
#   estatpharma   Estat Pharma (Action Stat Validação)
#
# Build:  docker build -t SEU_REGISTRY/keycloak:21.1.2-estat .
# Push:   docker push SEU_REGISTRY/keycloak:21.1.2-estat
#
# Depois do deploy, em cada realm: Realm settings → Themes → Login theme

ARG KEYCLOAK_VERSION=21.1
FROM quay.io/keycloak/keycloak:${KEYCLOAK_VERSION}
LABEL author="hirowat2"
LABEL project="keycloak21"

COPY --chown=keycloak:keycloak themes/ /opt/keycloak/themes/
