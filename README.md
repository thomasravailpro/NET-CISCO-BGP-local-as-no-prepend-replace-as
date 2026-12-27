# BGP AS migration with local-as, no-prepend and replace-as

Cisco IOS XE configuration for a router that moves to a new AS without any change on the customer side.

![Topology](images/topology.svg)

The whole solution is one line on R2:

```
neighbor 10.0.25.2 local-as 65200 no-prepend replace-as
```

- **[GUIDE.md](GUIDE.md)**: the context, then each command with the tables before and after
- **[configs/](configs/)**: the final configuration of the five routers

Tested in Cisco Modeling Labs 2.10 with IOL XE 17.16 routers.
