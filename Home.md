This is information on the Restore repo. As of this writing (7/12/16), this is in-progress, but the intention is for the WIKI to to provide info and guidance about it.

Restore contains code intended to replace DsResource in Desk agent V3. The idea is to build something that is simpler to maintain and use than DsResource that leverages technology that should improve performance such as the Redux store. A [DsResource Replacement Design Doc](https://docs.google.com/document/d/1wSxpmN2upnovRDFIxsQNpCCbfyww13s0npw71Y2VbXI/edit#) describes Restore's current design. There are also some UML docs for parts of the library: [Persistor Classes](https://www.gliffy.com/go/html5/10932693) and [Adapter Classes](https://www.gliffy.com/go/html5/10951159). 

There are two other associated repo's: 

1. [Desk Macros POC](https://github.com/jacobmumm/rx-angular-poller): This is a runnable application built to demonstrate how macros could be handled in agent using a Redux store. It should be able to use the poller (see next item) to interact with a local Desk installation. The intention is for it to use Restore, but as of this writing (7/22/16) that is still a work in progress since Restore isn't fully working. After cloning, running ```npm install```, you start it by running ```npm start```. 

1. [rx-angular-poller](https://github.com/jacobmumm/rx-angular-poller): This is an "Observable poller built with RxJS" built by Jake. It allows the POC to interact with a running Desk installation. Here's basic steps to get it running for use with the POC: 
   1. Clone it locally
   1. npm install
   1. Copy config.json.demo to config.json and edit it with the URL and username/password for the local Desk installation. 
   1. Run ```node server.js```

Back to Restore, first is a [[Glossary]] of terms that apply. 

Second, though perhaps it belongs in the glossary is a list of [[Libraries]]. That's a list of the libraries and tools used to build Restore which also most likely apply to the associated POC.  
