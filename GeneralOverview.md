
HomePortals is a web development framework focused on handling both the content and presentation of websites. HomePortals can be used as a standalone framework or plugged into a larger application with its own architecture, such as a traditional MVC framework. HomePortals provides developers a pluggable platform in which web pages can be built or assembled by aggregating multiple discrete elements and modules into a single unit.

Using HomePortals, a developer needs to only specify which elements will be displayed on a page and in which layout regions. The engine will handle the instantiation, execution and rendering of these elements and will display everything as a fully rendered HTML page.



# Features

Here are some features that are part of the HomePortals engine or environment:

* Object-oriented architecture.
* [[Plays nice|MVCFrameworkIntegration]] with traditional MVC frameworks.
* Provides a great foundation for building custom [[authoring|pluginsCMS]] and [CMS](http://www.coldbricks.com) tools.
* Configurable either by using an XML settings document or programmatically by building a [[configuration bean object|ConfigurationAndSettings]].
* Entire environment is contained within a [[singleton instance|HomePortalsEngine]], so that it can be used within a larger application and with DI (Dependency Injection) frameworks.
* [[wiki:HomePortalsPages Page definitions]] can be read from XML documents or assembled dynamically using objects.
* Page documents can be stored either on the [[file system|PageProvider]](default) or on a [[database|HomePortalsPages#StoringPagesonaDatabase]].
* Keeps your site content organized using [[resource libraries|ResourceLibraries]].
* Extensible via [[plugins|HomePortalsPlugins]].
* Multiple page and module layouts [[templates|HomePortalsTemplates]].
* Custom [[content renderers|ContentRenderers]].


# Extending HomePortals
The HomePortals platform is designed so that it can be easily extended. There are multiple hook points and features that allow you to customize pretty much every aspect of the HomePortals environment.

The following are the main avenues for extension and customization:

* [[Custom Page and Module templates|HomePortalsTemplates]]
* [[Custom Content Tag Renderers|ContentRenderers]]
* [[Custom Resource Types|ResourceLibraries]]
* [[HomePortals Plugins|HomePortalsPlugins]]
