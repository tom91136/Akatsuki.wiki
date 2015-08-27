## Motivation

Currently, we have [Icepick](https://github.com/frankiesardo/icepick) and possibly some other libraries that I'm not aware of. The main motivation for this library is due to the inflexibility of Icepick. Icepick does not support [Parceler](https://github.com/johncarl81/parceler) which is a deal breaker for me (there's a [discussion](https://github.com/frankiesardo/icepick/pull/20) on why that's the case). Incompatibility between Parceler and Icepick does not justify the creation of a another library, I could have forked Icepick and added the support myself and be happy. But no, I want to see how APT works so I did a [clean room implementation](https://en.wikipedia.org/wiki/Clean_room_design) of Icepick and added some other features.


#### Compatibility with other libraries

- [Parceler](https://github.com/johncarl81/parceler) - Confirmed (Plugin Available)
- [Butterknife](https://github.com/JakeWharton/butterknife) - Confirmed
- [ParcelablePlease](https://github.com/sockeqwe/ParcelablePlease) - Confirmed
- [FragmentArgs](https://github.com/sockeqwe/FragmentArgs) - Unconfirmed