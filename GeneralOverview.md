[[PageOutline]]
HomePortals is a web development framework focused on handling both the content and presentation of websites. HomePortals can be used as a standalone framework or plugged into a larger application with its own architecture, such as a traditional MVC framework. HomePortals provides developers a pluggable platform in which web pages can be built or assembled by aggregating multiple discrete elements and modules into a single unit.

Using HomePortals, a developer needs to only specify which elements will be displayed on a page and in which layout regions. The engine will handle the instantiation, execution and rendering of these elements and will display everything as a fully rendered HTML page.

[[br]]

# Features

Here are some features that are part of the HomePortals engine or environment:

* Object-oriented architecture.
* [wiki:MVCFrameworkIntegration Plays nice] with traditional MVC frameworks.
* Provides a great foundation for building custom [wiki:pluginsCMS authoring] and [CMS](http://www.coldbricks.com) tools.
* Configurable either by using an XML settings document or programmatically by building a [wiki:ConfigurationAndSettings configuration bean object].
* Entire environment is contained within a [wiki:HomePortalsEngine singleton instance], so that it can be used within a larger application and with DI (Dependency Injection) frameworks.
* [wiki:HomePortalsPages Page definitions] can be read from XML documents or assembled dynamically using objects.
* Page documents can be stored either on the [wiki:PageProvider file system] (default) or on a [wiki:HomePortalsPages#StoringPagesonaDatabase database].
* Keeps your site content organized using [wiki:ResourceLibraries resource libraries].
* Extensible via [wiki:HomePortalsPlugins plugins].
* Multiple page and module layouts [wiki:HomePortalsTemplates templates].
* Custom [wiki:ContentRenderers content renderers].

[[br]]
# Extending HomePortals
The HomePortals platform is designed so that it can be easily extended. There are multiple hook points and features that allow you to customize pretty much every aspect of the HomePortals environment.

The following are the main avenues for extension and customization:

* [wiki:HomePortalsTemplates Custom Page and Module templates]
* [wiki:ContentRenderers Custom Content Tag Renderers]
* [wiki:ResourceLibraries Custom Resource Types]
* [wiki:HomePortalsPlugins HomePortals Plugins]
