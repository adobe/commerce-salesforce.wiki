# Configure AEM to SFCC replication

This document describes the configuration & customizing possibilities of content export and replication process of the AEM SFCC connector.

## Content Publish Process
The publishing process of AEM content (pages, assets or content slot configurations) to SFCC operates as follows:
1. Author published a page / asset in AEM, this can be direct, via activate later or via a custom workflow
2. Configured SFCC replication agent calls the SFCC ContentBuilder implementation
3. Demandware ContentBuilder
   1. calls one (or multiple) plugins (see below) to prepare the content to be exported
   2. serializes the prepared content object
4. Configured SFCC replication agent calls the SFCC TransportHandler implementation
5. Demandware TransportHandler
   1. picks up the serialized content object
   2. calls appropriate plugin based on the API type (OCAPI or WebDAV)
   3. plugin pushes the serialized content based SFCC sandbox