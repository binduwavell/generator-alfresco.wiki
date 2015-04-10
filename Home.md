# Welcome to the Alfresco yeoman generator project!

The [Alfresco](http://alfresco.com) generator for [Yeoman](http://yeoman.io) can generate an Alfresco development project based off of the [all-in-one archetype](https://artifacts.alfresco.com/nexus/content/repositories/alfresco-docs/alfresco-sdk-aggregator/latest/archetypes/alfresco-allinone-archetype/index.html), which is part of the [Alfresco SDK](https://artifacts.alfresco.com/nexus/content/repositories/alfresco-docs/alfresco-sdk-aggregator/latest/index.html), version 2.0 and above. As such, it targets Alfresco 5.0 and above.

Once we have the generator published to the npm repo you will be able to install it like this:

    npm install generator-alfresco -g

As that step has not been completed, you'll have to follow the developer setup steps:

    # if you are on a mac and you don't have homebrew
    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    # if you don't have node, you need to install it; on a mac you can use
    brew install node
    # if you don't have yeoman, you need to install it
    npm install yo -g
    # pull down the sources for the alfresco generator
    cd <location where you place projects>
    git clone git@github.com:binduwavell/generator-alfresco.git
    # install dependencies
    cd generator-alfresco
    npm install
    # and make sure it is avalable
    npm link

Once you have yeoman and generator-alfresco installed:

    yo alfresco

will walk you through a series of questions and then, based on your answers, generate an Alfresco all-in-one project.

## Sub-generators

* [[amp]]
* [[repo-action]]
* [[behavior]]
* [[webscript]]

## Additional documentation

* [[Design]]
* [[How To Add An Amp]]