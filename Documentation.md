

# SSI
https://myweb.rz.uni-augsburg.de/~wagjohan/openssi/

# Behaviour generation

## Selecting what behaviour generator to use
You can choose between two behaviour generators that come with ARIA-VALUSPA: GRETA or LIVING-ACTOR (LA).

There is a parameter in the config file (beta brunch) ARIA/System/Agent-Output/bin/Agent-Output.ini that specifies the behaviour realiser to use: GRETA or LIVING-ACTOR. The parameter name is System.animEngine.

If System.animEngine = GRETA the OgrePlayer is lunched, the environment is currently work in progress with the new background picture that will replace the 3D office.

If System.animEngine = LIVING-ACTOR, then LA should be running with the agent loaded and the Greta to LA connector lunched.