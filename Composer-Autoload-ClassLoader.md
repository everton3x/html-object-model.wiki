Composer\Autoload\ClassLoader
===============

ClassLoader implements a PSR-0, PSR-4 and classmap class loader.

$loader = new \Composer\Autoload\ClassLoader();

    // register classes with namespaces
    $loader->add('Symfony\Component', __DIR__.'/component');
    $loader->add('Symfony',           __DIR__.'/framework');

    // activate the autoloader
    $loader->register();

    // to enable searching the include path (eg. for PEAR packages)
    $loader->setUseIncludePath(true);

In this example, if you try to use a class in the Symfony\Component
namespace or one of its children (Symfony\Component\Console for instance),
the autoloader will first look for the class under the component/
directory, and it will then fallback to the framework/ directory if not
found before giving up.

This class is loosely based on the Symfony UniversalClassLoader.


* Class name: ClassLoader
* Namespace: Composer\Autoload





Properties
----------


### $prefixLengthsPsr4

    private mixed $prefixLengthsPsr4 = array()





* Visibility: **private**


### $prefixDirsPsr4

    private mixed $prefixDirsPsr4 = array()





* Visibility: **private**


### $fallbackDirsPsr4

    private mixed $fallbackDirsPsr4 = array()





* Visibility: **private**


### $prefixesPsr0

    private mixed $prefixesPsr0 = array()





* Visibility: **private**


### $fallbackDirsPsr0

    private mixed $fallbackDirsPsr0 = array()





* Visibility: **private**


### $useIncludePath

    private mixed $useIncludePath = false





* Visibility: **private**


### $classMap

    private mixed $classMap = array()





* Visibility: **private**


### $classMapAuthoritative

    private mixed $classMapAuthoritative = false





* Visibility: **private**


### $missingClasses

    private mixed $missingClasses = array()





* Visibility: **private**


### $apcuPrefix

    private mixed $apcuPrefix





* Visibility: **private**


Methods
-------


### getPrefixes

    mixed Composer\Autoload\ClassLoader::getPrefixes()





* Visibility: **public**




### getPrefixesPsr4

    mixed Composer\Autoload\ClassLoader::getPrefixesPsr4()





* Visibility: **public**




### getFallbackDirs

    mixed Composer\Autoload\ClassLoader::getFallbackDirs()





* Visibility: **public**




### getFallbackDirsPsr4

    mixed Composer\Autoload\ClassLoader::getFallbackDirsPsr4()





* Visibility: **public**




### getClassMap

    mixed Composer\Autoload\ClassLoader::getClassMap()





* Visibility: **public**




### addClassMap

    mixed Composer\Autoload\ClassLoader::addClassMap(array classMap)





* Visibility: **public**


#### Arguments
* classMap **array** - &lt;p&gt;Class to filename map&lt;/p&gt;



### add

    mixed Composer\Autoload\ClassLoader::add(string prefix, array|string paths, bool prepend)

Registers a set of PSR-0 directories for a given prefix, either
appending or prepending to the ones previously set for this prefix.



* Visibility: **public**


#### Arguments
* prefix **string** - &lt;p&gt;The prefix&lt;/p&gt;
* paths **array|string** - &lt;p&gt;The PSR-0 root directories&lt;/p&gt;
* prepend **bool** - &lt;p&gt;Whether to prepend the directories&lt;/p&gt;



### addPsr4

    mixed Composer\Autoload\ClassLoader::addPsr4(string prefix, array|string paths, bool prepend)

Registers a set of PSR-4 directories for a given namespace, either
appending or prepending to the ones previously set for this namespace.



* Visibility: **public**


#### Arguments
* prefix **string** - &lt;p&gt;The prefix/namespace, with trailing &#039;\&#039;&lt;/p&gt;
* paths **array|string** - &lt;p&gt;The PSR-4 base directories&lt;/p&gt;
* prepend **bool** - &lt;p&gt;Whether to prepend the directories&lt;/p&gt;



### set

    mixed Composer\Autoload\ClassLoader::set(string prefix, array|string paths)

Registers a set of PSR-0 directories for a given prefix,
replacing any others previously set for this prefix.



* Visibility: **public**


#### Arguments
* prefix **string** - &lt;p&gt;The prefix&lt;/p&gt;
* paths **array|string** - &lt;p&gt;The PSR-0 base directories&lt;/p&gt;



### setPsr4

    mixed Composer\Autoload\ClassLoader::setPsr4(string prefix, array|string paths)

Registers a set of PSR-4 directories for a given namespace,
replacing any others previously set for this namespace.



* Visibility: **public**


#### Arguments
* prefix **string** - &lt;p&gt;The prefix/namespace, with trailing &#039;\&#039;&lt;/p&gt;
* paths **array|string** - &lt;p&gt;The PSR-4 base directories&lt;/p&gt;



### setUseIncludePath

    mixed Composer\Autoload\ClassLoader::setUseIncludePath(bool useIncludePath)

Turns on searching the include path for class files.



* Visibility: **public**


#### Arguments
* useIncludePath **bool**



### getUseIncludePath

    bool Composer\Autoload\ClassLoader::getUseIncludePath()

Can be used to check if the autoloader uses the include path to check
for classes.



* Visibility: **public**




### setClassMapAuthoritative

    mixed Composer\Autoload\ClassLoader::setClassMapAuthoritative(bool classMapAuthoritative)

Turns off searching the prefix and fallback directories for classes
that have not been registered with the class map.



* Visibility: **public**


#### Arguments
* classMapAuthoritative **bool**



### isClassMapAuthoritative

    bool Composer\Autoload\ClassLoader::isClassMapAuthoritative()

Should class lookup fail if not found in the current class map?



* Visibility: **public**




### setApcuPrefix

    mixed Composer\Autoload\ClassLoader::setApcuPrefix(string|null apcuPrefix)

APCu prefix to use to cache found/not-found classes, if the extension is enabled.



* Visibility: **public**


#### Arguments
* apcuPrefix **string|null**



### getApcuPrefix

    string|null Composer\Autoload\ClassLoader::getApcuPrefix()

The APCu prefix in use, or null if APCu caching is not enabled.



* Visibility: **public**




### register

    mixed Composer\Autoload\ClassLoader::register(bool prepend)

Registers this instance as an autoloader.



* Visibility: **public**


#### Arguments
* prepend **bool** - &lt;p&gt;Whether to prepend the autoloader or not&lt;/p&gt;



### unregister

    mixed Composer\Autoload\ClassLoader::unregister()

Unregisters this instance as an autoloader.



* Visibility: **public**




### loadClass

    bool|null Composer\Autoload\ClassLoader::loadClass(string class)

Loads the given class or interface.



* Visibility: **public**


#### Arguments
* class **string** - &lt;p&gt;The name of the class&lt;/p&gt;



### findFile

    string|bool Composer\Autoload\ClassLoader::findFile(string class)

Finds the path to the file where the class is defined.



* Visibility: **public**


#### Arguments
* class **string** - &lt;p&gt;The name of the class&lt;/p&gt;



### findFileWithExtension

    mixed Composer\Autoload\ClassLoader::findFileWithExtension(mixed class, mixed ext)





* Visibility: **private**


#### Arguments
* class **mixed**
* ext **mixed**


