# Proof-of-concept Digital Twin Server for Cattle

This is an [Eclipse Basyx V2](https://basyx.org/#/) based server that provides digital representatives of individual cattle as [Asset Administration Shells](https://reference.opcfoundation.org/specs/OPC-30270/4). The containerized off-the-shelf Eclipse BaSyx components were configured with the help of [BaSyx Starter Kit](https://basyx.org/#/).

The AAS environment is initialized with Digital Twin instances of nine bulls and an AAS Shell template [1].

This repository contributes to the development of the Digital Product Passport of cattle in the Digi4Live project.


## How to run the BaSyx containers
To run the BaSyx containers, you need to have Docker installed on your device.

1. Open a terminal and navigate to the folder where `docker-compose.yml` file is located.
2. Run the following command to start the BaSyx containers:
```
docker compose up -d
# OR
docker compose up --no-attach mongo
```

## Access the BaSyx containers
- AAS Environment: [http://localhost:8081](http://localhost:8081)
- AAS Registry: [http://localhost:8082](http://localhost:8082)
- Submodel Registry: [http://localhost:8083](http://localhost:8083)
- AAS Web UI: [http://localhost:3000](http://localhost:3000)


## Import your own Asset Administration Shells
To include your own Asset Administration Shells, you can either add an AASX file in the `aas` folder before starting the containers, or use the AAS Web UI to upload them.


## Debugging

### Shells or Submodels do not seem to update
**Problem description:** I stopped the containers, then replaced the AASX file in the 'aas' folder with my own file. When I rerun the containers, the AAS Web UI still shows me the old content from the previous AASX file.

**Reason:** The AAS Shells and Submodels are stored in a Mongo database, so they will be retained as long as the Mongo container exists. Furthermore, if a Shell or Submodel id in your new AASX file clashes with an existing id, it cannot be imported to the registries.

**Solution:** Remove the docker container 'mongo' to discard all Shells and Submodels, or delete the Shells/Submodels manually in the AAS Web UI. Then rerun the AAS Environment container.


## Acknowledgements

This work was supported by the European Union’s Horizon Europe Coordination and Support Action [grant number 101134866], project Digi4Live, https://digi4live.eu/.


## References

[1] Ryynänen, M. K., Bergeret, A., & Pastell, M. (2026). Data models for the proof-of-concept Digital Twin of cattle (Version 2.0.0). Zenodo. https://doi.org/10.5281/zenodo.24586010