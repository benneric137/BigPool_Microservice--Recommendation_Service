# First user story

## Receive Recommendations
As a user, I want personalized recommendations so that I can discover relevant content more easily.

## Functional requirements
Given a user's activity history, when a recommendation request is submitted, then the microservice returns recommended items based on that activity.

## Quality attributes & Non-functional requirements
Performance: Given a recommendation request, when recommendations are generated, then the results must be returned within 3 seconds.


# Second user story

## Update Recommendation Preferences
As a user, I want to modify my recommendation settings so that recommendations better match my interests.

## Functional requirements
Given a user updates recommendation settings, when the changes are submitted, then the microservice saves the new settings.

## Quality attributes & Non-functional requirements
Usability: Given saved recommendation settings, when a user requests their settings, then they are displayed in a readable format.
