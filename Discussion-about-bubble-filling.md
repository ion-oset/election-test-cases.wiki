The ABC App must be able to take a ballot description from the Ballot Maker App, interview the user for choices based on that ballot description, and generate a printable ballot image with the user's choices properly marked. For the ABC App, there seem to be several open questions:

1. How does the App know where to place the marks?
2. How does the App actually make the marks?

The BallotStudio App is able to emit a JSON-formatted set of "bubbles", which appear to be coordinates (would someone please confirm?) It is also able to draw bubbles on a canvas (see, e.g.[the Choice class's draw method](https://github.com/TrustTheVote-Project/BallotStudio/blob/8bdb5e9093e92e4bb71d24209f4fcc2ca61f8056/draw/draw.py#L118) and [The InstructionsHeader class](https://github.com/TrustTheVote-Project/BallotStudio/blob/8bdb5e9093e92e4bb71d24209f4fcc2ca61f8056/draw/draw.py#L650).  Why can't the ABC App use this metadata?

