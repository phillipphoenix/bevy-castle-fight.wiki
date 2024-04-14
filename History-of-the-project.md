This document exists to record milestones of the project, making the history of the development available.

# Early days - March 2024

The project was started by Phillip Phoelich in March 2024. Initially, he was the sole developer on the game.

His reasons for starting the project was because he enjoyed making games as a hobby, he wanted to learn Rust and Bevy and also thought it could be cool with a clone of the Warcraft III Custom Map Castle Fight to play with friends at LAN parties.

_The very first gif of the project:_

![bevy-project](https://github.com/phillipphoenix/bevy-castle-fight/assets/1041154/e481f775-cfa1-4e3b-9775-16ae924f32dd)

A little more work was done during this period with some further improvements:

![bevy-project-2](https://github.com/phillipphoenix/bevy-castle-fight/assets/1041154/7386dcfa-3cac-4c50-a8e4-981ea3f8c2dd)

_Showing units dealing damage_

![bevy-project-3 - attacking](https://github.com/phillipphoenix/bevy-castle-fight/assets/1041154/29fc0f18-323b-4e21-a8e3-b6e424729018)

_Showing building placement_

![bevy-project-4 - building placement](https://github.com/phillipphoenix/bevy-castle-fight/assets/1041154/2f8d63dc-9a85-4c79-91bd-86318aa658b3)

_Loading a map made in LDtk_

![bevy-project-5 - loading map](https://github.com/phillipphoenix/bevy-castle-fight/assets/1041154/1ad1bf72-f863-47ea-86ff-b2773f89764f)


# A team is formed - 26th of March 2024

After discussing the project with some friends and colleagues, the game Phillip had started working on alone, became a group project.

The team grew to include the following people:

- Mikkel
- Rasmus
- Phillip

We had an initial meeting, talking about the project and defining some tasks:

![image](https://github.com/phillipphoenix/bevy-castle-fight/assets/1041154/4eb4bfb3-1e0f-4f6e-b49f-a6479686fc5b)

# The project is starting to take shape - 14th of April 2024

Another person joined the group: Joshua.
He has previously worked with Phillip on other game projects.

The project has also had some major improvements. It was restructured to better separate concerns and make it easier to see which code relates to what (and to allow multiple people to more easily work on the project at the same time).

Vision was implemented using a KD-tree. This means that for instance units can detect potential targets within a certain range of them. Before this had been implemented using sensor colliders, which had some problems.

A leap has also been made to make be able to define factions as files. A prototype faction is taking shape. The file can define the buildings and units available to a faction including the components to be added to each building or unit. This gives a great deal of flexibility for later, including the potential to add modding into the game.

The game has also been separated into some states like Main Menu and In Game. This work also resulted in a very basic main menu with a play button.

Here is a gif of the current state of the game:
![bevy-project-7 - using-faction](https://github.com/phillipphoenix/bevy-castle-fight/assets/1041154/1d197f9c-8ce5-4eb6-adc1-a710beb1f3e4)
