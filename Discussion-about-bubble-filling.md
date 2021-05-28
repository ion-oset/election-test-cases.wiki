# Desiderata
The ABC App must be able to take a ballot description from the Ballot Maker App, interview the user for choices based on that ballot description, and generate a printable ballot image with the user's choices properly marked.

In the BallotStudio app, one can see a json-formatted set of "bubbles", which appear to be coordinates (would someone please confirm?)

The Choice class includes a draw method:
https://github.com/TrustTheVote-Project/BallotStudio/blob/8bdb5e9093e92e4bb71d24209f4fcc2ca61f8056/draw/draw.py#L118

The InstructionsHeader class also knows how to draw a bubble:
https://github.com/TrustTheVote-Project/BallotStudio/blob/8bdb5e9093e92e4bb71d24209f4fcc2ca61f8056/draw/draw.py#L650