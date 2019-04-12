Als je met `#include` een header file include, dan wil je dat eigenlijk alleen maar als die niet al eerder geïnclude is. Er zijn twee technieken om dat te doen: Met `#ifdef`:

    #ifndef MACHINES_H
    #define MACHINES_H
    
    // Hier de rest van de headerfile
    
    #endif

of met `#pragma once`:

    #pragma once
    
    // Hier de rest van de headerfile

Oude compilers ondersteunden geen `#pragma once`, maar gelukkig doen alle compilers die je vandaag de dag zult tegenkomen dat wel. Gelukkig maar, want `#pragma once` heeft flink wat voordelen boven de `#ifdef` constructie:
* Je hoeft niet een include guard (hier `MACHINES_H`) te verzinnen die uniek moet zijn
* Je kunt niet de `#endif` vergeten
* De compiler kan ze sneller verwerken, omdat hij (indien nodig) kan ophouden met de file lezen zodra hij de `#pragma once` ziet, en niet op zoek hoeft naar een `#endif` om te zien of daar misschien nog wat achter staat.