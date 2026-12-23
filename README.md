# Staff Update Form

A web application for submitting SDPR SDD staff updates, built with React and Node.js.

## Project Purpose

This tool provides a webform for staff to submit updates such as new hires, information changes, temporary appointments, position movements, and exits. It uses Keycloak for authentication, and sends pdf forms as email notifications.

The form uses both a client and a server backend. The form is presented and information is collected using the client frontend, and the backend is being used to send the email.

## Links

- GitHub: https://github.com/bcgov/staff-update-form
- OpenShift (Silver): https://console.apps.silver.devops.gov.bc.ca/k8s/cluster/projects/bcd07f-prod (replace `-prod` with `-dev`, `-test` or `-tools`)
- Product Registry (OpenShift access is granted to the Product Owner and Technical Leads listed here): https://registry.developer.gov.bc.ca/home

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- npm
- `oc` CLI, logged in with the login command from the OpenShift console (user menu > Copy login command)

### Installation

```sh
git clone https://github.com/bcgov/staff-update-form.git
cd staff-update-form/client
npm install
npm start
```

The mail server is in `server/` (`npm install`, then `npm start`; it listens on port 3001).

### Configuration

Client settings are environment variables, set in OpenShift:

- `REACT_APP_MAIL_SERVER_URL`: URL of the mail server
- `REACT_APP_STAFFING_EMAIL`: address the PDFs are sent to
- `REACT_APP_FINANCE_EMAIL`: finance address that is BCC'd
- `REACT_APP_KEYCLOAK_URL`: Keycloak URL (Keycloak realm `standard`, client `staff-update-form-6031`)

The server uses `JWKS_URL` to validate Keycloak tokens.

### Building for Dev

```sh
oc -n bcd07f-dev start-build staff-update-form --follow
oc -n bcd07f-dev set image deployment/staff-update-form staff-update-form=staff-update-form:latest
oc -n bcd07f-dev tag bcd07f-dev/staff-update-form:latest staff-update-form:latest

oc -n bcd07f-dev start-build staff-update-form-server --follow
oc -n bcd07f-dev set image deployment/staff-update-form-server staff-update-form-server=staff-update-form-server:latest
oc -n bcd07f-dev tag bcd07f-dev/staff-update-form-server:latest staff-update-form-server:latest
```

### Building for Test

```sh
oc -n bcd07f-test start-build staff-update-form --follow
oc -n bcd07f-test set image deployment/staff-update-form staff-update-form=image-registry.openshift-image-registry.svc:5000/bcd07f-test/staff-update-form:latest
oc -n bcd07f-test tag bcd07f-test/staff-update-form:latest staff-update-form:latest

oc -n bcd07f-test start-build staff-update-form-server --follow
oc -n bcd07f-test set image deployment/staff-update-form-server staff-update-form-server=staff-update-form-server:latest
oc -n bcd07f-test tag bcd07f-test/staff-update-form-server:latest staff-update-form-server:latest
```

### Building for Prod

```sh
oc -n bcd07f-prod start-build staff-update-form --follow
oc -n bcd07f-prod set image deployment/staff-update-form staff-update-form=staff-update-form:latest
oc -n bcd07f-prod tag bcd07f-prod/staff-update-form:latest staff-update-form:latest

oc -n bcd07f-prod start-build staff-update-form-server --follow
oc -n bcd07f-prod set image deployment/staff-update-form-server staff-update-form-server=staff-update-form-server:latest
oc -n bcd07f-prod tag bcd07f-prod/staff-update-form-server:latest staff-update-form-server:latest
```

### Checking a Deploy

After a deploy, confirm new pods started (the AGE column should be recent):

```sh
oc -n bcd07f-prod get pods
```

If a pod did not restart, restart it:

```sh
oc -n bcd07f-prod rollout restart deployment/staff-update-form
oc -n bcd07f-prod rollout restart deployment/staff-update-form-server
```

## Deployment

See the `/client/Dockerfile` for containerization instructions.

Each environment builds its own image from GitHub, so push your changes before building. Build and check dev, then test, then prod.

The BuildConfigs live in OpenShift; `server/server-buildconfig.yaml` in this repo is out of date. To see the current ones, run `oc -n bcd07f-prod get bc -o yaml`.

`.github/build-and-deploy.yaml` (GitHub Actions with Helm) is not in `.github/workflows/`, so GitHub does not run it. Deploys are done with the `oc` commands above.

