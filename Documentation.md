TriviaQuest - Developed by Simon_Flash (mcsimonflash@gmail.com)  
Current Version: 1.3.0  
Status: Suspended -> Updates limited to fixing bugs/issues  

***

## Command List
`/TriviaQuest`: Opens the in-game command documentation  
`/TriviaQuest AnswerTrivia <Answer>`: Answers a trivia question with `Answer`  
`/TriviaQuest AskTrivia <Trivia>`: Asks a trivia question `Trivia`  
`/TriviaQuest CancelTrivia <Opt-Player>` Cancels a players `Opt-Player` trivia, else yours  
`/TriviaQuest DisablePack <Pack>`: Prevents `Pack` trivia from being added to the pool  
`/TriviaQuest EnablePack <Pack>`: Allows `Pack` trivia to be added to the pool  
`/TriviaQuest PostTrivia`: Posts a trivia from the pool  
`/TriviaQuest ReloadTrivia`: Reloads the trivia pool  
`/TriviaQuest StartTrivia`: Starts the integrated trivia runner  
`/TriviaQuest StopTrivia`: Stops the integrated trivia runner  

If you'd like more control over TriviaQuest, try using `PostTrivia` with [CmdCalendar](https://github.com/SimonFlash/CmdCalendar/wiki)

***

## Permission List
`triviaquest.base`: Gives access to `/TriviaQuest` (required for commands)  
`triviaquest.answer`: Gives access to answering trivia  
->`triviaquest.answer.command`: Gives access to `AnswerTrivia`  
->`triviaquest.answer.chat`: Gives access to chat parsing for answers  
`triviaquest.ask`: Gives access to `AskTrivia`  
`triviaquest.cancel`: Gives access to canceling queued trivia  
-> `triviaquest.cancel.base`: Gives access to `CancelTrivia`  
-> `triviaquest.cancel.other`: Allows canceling of other's trivia  
`triviaquest.packs`: Gives access to trivia pack commands  
->`triviaquest.packs.disable`: Gives access to `DisablePack`  
->`triviaquest.packs.enable`: Gives access to `EnablePack`  
`triviaquest.trivia`: Gives access to trivia administration commands  
->`triviaquest.trivia.post`: Gives access to `PostTrivia`  
->`triviaquest.trivia.reload`: Gives access to `ReloadTrivia`  
`triviaquest.run`: Gives access to trivia activation commands   
->`triviaquest.run.start`: Gives access to `StartTrivia`  
->`triviaquest.run.stop`: Gives access to `StopTrivia`  

***

## Shorthand Notation
TriviaQuest contains a variety of aliases to make it easier to quickly run trivia in-game. Though these are meant to make using the plugin easier, it also opens up doors for issues from a mistype. Use the aliases you feel comfortable with!

`/TriviaQuest`, `/Trivia`, `/tq`  
`AnswerTrivia`, `Answer`, `ans`  
`AskTrivia`, `ask`  
`CancelTrivia`, `Cancel`, `can`  
`DisablePack`, `Disable`, `dp`  
`EnablePack`, `Enable`, `ep`  
`PostTrivia`, `Post`, `pt`  
`ReloadTrivia`, `Reload`, `rt`  
`StartTrivia`, `Start`, `on`  
`StopTrivia`, `Stop`, `off`   

***

## TriviaQuest
Usage: `/TriviaQuest`  
Permission: `triviaquest.base`  

The in-game documentation of TriviaQuest is, simply put, your best friend for quick references to commands, permissions, usage, the works. `TriviaQuest` is the base command for CmdCalendar, meaning that any player using the plugin's commands **must** have the permission for it.

Players with `triviaquest.answer.chat` have access to chat parsing regardless of any other permission

***

## AnswerTrivia
Usage: `/TriviaQuest AnswerTrivia <Answer>`  
->`Answer` is the answer to the current question  
Permission: `triviaquest.answer.command`, `triviaquest.answer.chat`  

Answers an active trivia question with `Answer`. Players with `triviaquest.answer.chat` have access to chat parsing regardless of any other permission.

***

## AskTrivia
Usage: `/TriviaQuest AskTrivia <Trivia>`  
->`Trivia` is the new trivia question to be asked  
Permission: `triviaquest.ask`  

Asks a new trivia question according to the following format: [Question] ans:[Answers]. Multiple answers can be declared by separating them with a comma `,`.

Example Question: `What is the square root of 49? ans:7,-7`

***

## CancelTrivia
Usage: `/TriviaQuest CancelTrivia <Opt-Player>`  
->`Opt-Player` is the player to cancel trivia from  
Permission: `triviaquest.cancel.base`, `triviaquest.cancel.other`  

Cancels a trivia question queued by the player `<Opt-Player`, else yourself.

***

## DisablePack
Usage: `/TriviaQuest DisablePack <Pack>`  
->`Pack` is the name of the TriviaQuest pack 
Permission: `triviaquest.packs.disable`  

Disables the pack `Pack`, preventing all trivia questions in the pack from being added to the pool. The pool must be reloaded through `ReloadTrivia`, `/Sponge plugin reload`, or a server restart for the changes to take effect.

***

## EnablePack
Usage: `/TriviaQuest EnablePack <Pack>`  
->`Pack` is the name of the TriviaQuest pack 
Permission: `triviaquest.packs.disable`  

Enables the pack `Pack`, allowing all trivia questions in the pack to be added to the pool. The pool must be reloaded through `ReloadTrivia`, `/Sponge plugin reload`, or a server restart for the changes to take effect.

***

## PostTrivia
Usage: `/TriviaQuest PostTrivia`  
Permission: `triviaquest.trivia.post`  

Asks the next trivia question from the pool. Questions are selected in a random order that will interate through the entire pool. Once the last question has been answered, the questions in the pool will be randomized into a new order and the process will repeat.

***

## ReloadTrivia
Usage: `/TriviaQuest ReloadTrivia`  
Permission: `triviaquest.trivia.reload`  

Reloads the trivia pool based on the config. This command should only be run after `DisablePack` or `EnablePack` to resync the pool with the enabled pack list.

***

## StartTrivia
Usage: `/TriviaQuest StartTrivia`  
Permission: `triviaquest.run.start`  

Activates the integrated runner to post a trivia question according to the interval set in the config for `config:trivia_interval`

***

## StopTrivia
Usage: `/TriviaQuest StopTrivia`  
Permission: `triviaquest.run.stop`  

Halts the integrated runner.

***