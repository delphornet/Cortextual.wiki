The overall project is called CortextualOpen, and it is broken into sub-projects to support specific pieces of the [Project Vision](http://www.delphor.net/#!cortextual-open/c6kj).

The Project Vision Describes four components of CortextualOpen, each of which is designed to operate a standalone project within the vision. Each of these components consist of multiple "bricks" that do specific things:

+ Delphor/Sense [Repo](https://github.com/delphornet/Sense) and project [Roadmap](http://www.delphor.net/#!sense/hlpq9)
+ Delphor/Ingest [Repo](https://github.com/delphornet/Ingest) and project [Roadmap](http://www.delphor.net/#!ingest/topnc)
+ Delphor/Enrich [Repo](https://github.com/delphornet/Enrich) and project [Roadmap](http://www.delphor.net/#!enrich/pb82z)
+ Delphor/Viz [Repo](https://github.com/delphornet/Viz) and project [Roadmap](http://www.delphor.net/#!visualize/v6diw)

The Architecture is organized around layers of functionality within each brick:

1. Basic frameworks (Sense, Ingest, Enrich, Viz) that can load transforms/routines 
2. Standard Dimple/Socket interfaces
3. Basic tools to load (for demonstration) morphing to extended basic tools
4. Administration of the chain
5. Specialty Tools
This is how all this stuff plays, including the interfaces and Product packages.

Our architecture is comprised of very small, very lightweight bricks with a lightweight C2 architecture.

![Cortextual Architecture Diagram](https://github.com/delphornet/Cortextual/blob/master/DelphorArchitecture.jpg)

The bricks themselves all have a standard design, consistent with our architecture framework.

![Cortextual Component Diagram](https://github.com/delphornet/Cortextual/blob/master/DelphorBrick.jpg)

When it's all put together, it should work like this.

![Cortextual Funny](https://github.com/delphornet/Cortextual/blob/master/avatar3401_15.gif)
