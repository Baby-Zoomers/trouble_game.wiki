Welcome to the wiki for Trouble, a Baby Zoomers project.

## Documentation
Here we have provided the documentation in the order in which it was conceived over the course of the project. In addition to the images of the diagrams linked in this document, you can find any of the draw.io files in [/trouble_documentation](https://github.com/Baby-Zoomers/trouble_game/tree/main/trouble_documentation)

### [Rubric and Spec Sheet](https://github.com/Baby-Zoomers/trouble_game/blob/main/trouble_documentation/Image:PDF%20Versions/Rubric%20and%20Spec%20Sheet%20Final.pdf)
We started the project with students in mind, who we imagined would receive a similar project to execute over the course of a quarter. You'll notice that "trouble" and "parcheesi" do not appear anywhere in the document. Initially, we imagined a project that allowed students to build any board game that they desired, but nudged them towards a more "simpler" game. We borrowed ideas from our own experiences, especially from Jordan's, and built out a week rubric of how we expected the students to grow their project. This artifact was aimed to meet the needs of the professor-customer who would need such a rubric to guide and evaluate students, and maintain transparency. 

### [Trouble Rules Spec](https://github.com/Baby-Zoomers/trouble_game/blob/main/trouble_documentation/Image:PDF%20Versions/Trouble%20Rules%20Spec.pdf)
The rules for the board game. The implementation of these rules is entirely in the backend. Of course we didn't invent our own rules, but there are several variations, and we compiled the rules for our game for reference here along with some images.

### Database Model
The database model has incurred many changes over the course of our development. [Here](https://github.com/Baby-Zoomers/trouble_game/blob/main/trouble_documentation/trouble%20database.pdf) you can an initial version of our game model, and the final one (pictured below, [link to draw.io file](https://github.com/Baby-Zoomers/trouble_game/blob/main/trouble_documentation/Image:PDF%20Versions/Data%20Model.jpg)). When comparing the two you can see that our ideas of what a "Player" is and how participation in a game is driven have changed quite a bit. Even something that started off so simple, the Piece object, has gained several new fields to help us keep track of where it came from, and where it is.

![](https://github.com/Baby-Zoomers/trouble_game/blob/main/trouble_documentation/Image:PDF%20Versions/Data%20Model.jpg)

### Game UX Flow
This is one of the first diagrams we created for how we wanted users to interact with our site. We listed features that we would like to see such as players choosing colors, an ai taking over on disconnect, the board turning and twisting so current player is on bottom, restricting one device to one game, and many, many more features that we simply did not build or chose to go in a different direction from.

![](https://github.com/Baby-Zoomers/trouble_game/blob/main/trouble_documentation/Image:PDF%20Versions/Game%20UX%20Flow.jpg)

### Trouble Board
This was a relatively small but helpful document when developing: it laid out the indices for each position on the board so that the FE devs and BE devs could be on the same page.

![](https://github.com/Baby-Zoomers/trouble_game/blob/main/trouble_documentation/Trouble%20board.png)

### Architecture Diagram
By the time we started doing the architecture diagram we had a pretty solid idea of what we would be building, and had already started divvying up the specific responsibilities amongst ourselves. This diagram provided the high level flow of how user interactions would propagate to changes in the data model.

![](https://github.com/Baby-Zoomers/trouble_game/blob/main/trouble_documentation/Image:PDF%20Versions/Architecture.jpg)

### UML Diagrams
#### Front End UML
Although we had been practicing with React for a bit when setting up this UML initially, we misunderstood how data flowed in React. The [initial version](https://github.com/Baby-Zoomers/trouble_game/blob/main/trouble_documentation/Image:PDF%20Versions/Front_End_UML.jpg) had data passing to and from children/parents, and it turned out to be a non-React way of thinking about things. After a few days we landed on our [current version](https://github.com/Baby-Zoomers/trouble_game/blob/main/trouble_documentation/Image:PDF%20Versions/Front_End_UML_React_version.jpg) (pictured below) which only had data (and two functions) flow down to children.

![](https://github.com/Baby-Zoomers/trouble_game/blob/main/trouble_documentation/Image:PDF%20Versions/Front_End_UML_React_version.jpg)

#### Back End UML
The backend UML was of great help in the beginning when we were dividing up where which responsibilities would lie. Much like the FE UML, we discovered that certain aspects were easier to implement using a different strategy, namely not using subscription methods, and adding more responsibility to the GameRoom class.

![](https://github.com/Baby-Zoomers/trouble_game/blob/main/trouble_documentation/Image:PDF%20Versions/Back_End_UML.jpg)

### Sequence Diagrams
These diagrams helped track how a message propagated through specific classes in our program.
#### Turn Sequence
What happens when you click a piece.
![](https://github.com/Baby-Zoomers/trouble_game/blob/main/trouble_documentation/Image:PDF%20Versions/Turn%20Sequence%20UML.jpg)

#### [Dice Roll](https://drive.google.com/open?id=1gRW0b1h4WbTRvZ9vIodU3_Qg8UJWTLgf)
What happens when you click "Roll Dice".
![](https://github.com/Baby-Zoomers/trouble_game/blob/main/trouble_documentation/Image:PDF%20Versions/Dice%20Roll%20Sequence%20UML.jpg)

### New Contributions and Pipeline
We created some diagrams of how we expect developers to add make changes to the application.
#### GitWorkFlow
![](https://github.com/Baby-Zoomers/trouble_game/blob/main/trouble_documentation/Image:PDF%20Versions/GitWorkFlow.jpg)

#### Continuous Integrations
![](https://github.com/Baby-Zoomers/trouble_game/blob/main/trouble_documentation/Image:PDF%20Versions/Continuous%20Integration%20Plan.jpg)
