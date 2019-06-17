# Configure AEM to SFCC replication

This document describes the configuration & customizing possibilities of content export and replication process of the AEM SFCC connector.

### Content Publish Process
The publishing process of AEM content (pages, assets or content slot configurations) to SFCC operates as follows:
1. Author publishes a page / asset in AEM; this can be direct, via activate later or via a custom workflow
2. Configured SFCC replication agent calls the SFCC ContentBuilder implementation
3. Demandware ContentBuilder
   1. calls one (or multiple) plugins (see below) to prepare the content to be exported
   2. serializes the prepared content object
4. Configured SFCC replication agent calls the SFCC TransportHandler implementation
5. Demandware TransportHandler
   1. picks up the serialized content object
   2. calls appropriate plugin based on the API type (OCAPI or WebDAV)
   3. plugin pushes the serialized content based SFCC sandbox

![Replication](../wiki/images/replication-process.png)

### Pluggable architecture of the SFCC ContentBuilder
To provide flexibility in publishing different AEM content resources like different page types, DAM assets etc. to SFCC, the SFCC ContentBuilder leverages a plugin architecture to delegate the content building steps. The ContentBuilder uses a JSON document to manage the AEM resource to be serialized and published. The ContentBuilder itself only creates the body of that JSON document but does not serialze any content; this is delegated to the appropriate plugins.
Plugins can be mapped to content resources by a) Sling resource type and/or b) content path and they need to provide a service ranking. Based on the resource type and the resource path the SFCC ContentBuilder will call all matching plugins by their service ranking. Each plugin will add (add & map page properties, render components to Velocity markup, etc) information to the JSON document. If multiple plugins add the same data to the JSON document the last wins.

The JSON document must contain the following minimum attributes:
* id: the id of the document - translates into the id of the artefact created at SFCC
* type: the type of SFCC export (at the moment this is only OCAPI or WebDAV)
* endpoint: object containing the instructions where and how to send the data (this is different based on the type)
* optional metadata: instructions to process the request (like, template information, webdav folder, etc.) 
* payload: the data to be send
   * for OCAPI this is a JSON object
   * for WebDAV this is a binary

#### Sample JSON documents

Content:
```{
   "api-type": "ocapi",
   "content-type": "content-asset",
   "api-endpoint": "/libraries/{library_id}/content/{id}",
   "library_id": "SiteGenesisSharedLibrary",
   "id": "womens",
   "payload": {
      "template": "/content/sitegenesis/templates/contenttemplate",
      "searchable": {"default": true},
      "online": {"default": true},
      "page_title": {"de-DE": "Damen"},
      "name": {"de-DE": "Damen Landing Page"},
      "c_body": {"de-DE": "\n\n    \n    \n    \n    <div class=\"category-slot parbase\">$include.slot('cat-landing-slotbanner','category', $ProductSearchResult.category, 'Large Category Landing Banner')\n<\/div>\n\n\n    <div class=\"parsys-column cq-colctrl-lt1\">\n        <div class=\"parsys_column cq-colctrl-lt1-c0\">\n            \n            <div class=\"parbase placeholder search-navigation\">$include.searchNavigation($pdict)\n<\/div>\n\n        <\/div>\n    \n        <div class=\"parsys_column cq-colctrl-lt1-c1\">\n            \n            <div class=\"category-slot parbase\">$include.slot('cat-landing-slotbottom2','category', $ProductSearchResult.category, 'Large Category Landing Banner')\n<\/div>\n\n        \n            \n            <div class=\"category-slot parbase\">$include.slot('cat-landing-slotbottom','category', $ProductSearchResult.category, 'Large Category Landing Banner')\n<\/div>\n\n        <\/div>\n    <\/div>\n    <div style=\"clear:both\"><\/div>\n    \n    \n\n"}
      }
   }
```

Asset:
```{
   "api-type": "webdav",
   "content-type": "static-asset",
   "webdav-endpoint": "/on/SFCC.servlet/webdav/Sites/Libraries/{library_id}/{scope}",
   "library_id": "SiteGenesisSharedLibrary",
   "scope": "default",
   "id": "asset.jpg",
   "path": "/content/dam/dwre/asset.jpg",
   "payload": {
      "size": 19720,
      "mimetype": "image/jpeg",
      "base64": true,
      "data": "/9j/4AAQSkZJRgABAgA ... 6fJHZUipOnFrTX8j//2Q==\r\n"
      }
   }
```

## Configuration
### Common
SFCC Client, SFCC Access Token provider & WebDAV credentials > see [installation instructions](../wiki/Set-up-&-configuration-instructions)
Most of the OSGI services are already pre-configured to work with the SFCC SiteGenesis storefront. These configurations must be adapted to the project needs.

### Component Preview 
Configure the preview service endpoints of the SFCC instance and the Velocity rendering template to be used.

![Preview](../wiki/images/preview.png)

## Replication ContentBuilder & plugins
### ContentBuilder Plugin for Page > Content Asset transformation
This ContentBuilder plugin is responsible for the Page > Content Asset transformation and the mapping of page properties to content asset attributes. It does not render the body content. That is handled by a separate plugin.
The plugin will only be triggered for configured resource types which are on the supported list and not on the ignored list.
To customize the page property mapping, change the config for "Page attribute mapping". The format consists off three parts: <JCR property name>;<SFCC attribute name>;<type>
* JCR property name = property name of the AEM page
* SFCC attribute name = attribute name of the content asset, this must match the technical attribute name used by OC API
* type (optional) = type of the multi-value attribute use "i18n" for translated attributes and "site" for site-specific attributes, all other types are ignored

![Preview](../wiki/images/content-builder-contentasset.png)

### ContentBuilder Plugin for Page parsys > Content Asset body transformation
This ContentBuilder plugin renders the AEM page parsys into Velocity & HTML markup stored in the c_body of the content asset. The plugin will only be triggered for configured resource types which are on the supported list and not on the ignored list.

![Preview](../wiki/images/content-builder-parsys.png)

### ContentBuilder Plugin for DAM Asset > static file asset transformation
ContentBuilder plugin for exporting AEM DAM assets to static files on the SFCC WebDAV share.

![Preview](../wiki/images/content-builder-asset.png)

### ContentBuilder Plugin for Page > Velocity rendering template transformation
Plugin to transform and render AEM pages of the configured resource type to Velocity template files uses for page rendering at SFCC.

![Preview](../wiki/images/content-builder-template.png)

### ContentBuilder Plugin for Page > Content Slot Configuration transformation
Plugin to transform and render AEM pages using a content slot config template of the configured resource type to Content Slot Configuration within SFCC.

![Preview](../wiki/images/content-builder-contentslot.png)

## Replication TransportHandler & plugins
### TransportHandler Plugin Content Assets
TransportHandler plugin to deliver content assets JSON data via OCAPI.
### TransportHandler Plugin Content Assets Folder
TransportHandler plugin to associate content assets to selected content folders via OCAPI.
### TransportHandler Plugin for WebDAV
TransportHandler plugin to deliver static assets, template files etc. to a WebDAV share.

Depending on the SFCC instance this TransportHandler Plugin needs some extra configuration to work with SFCC 2FA for WebDAV and client certificates. The WebDAV client certificate must be imported into JVM keystore which must be configured of the DemandwareClientImpl config (see above). Additionally the certificate based WebDav endpoint must be set for this transport handler. See SFFC documentation for details.