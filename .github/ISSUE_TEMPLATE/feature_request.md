name: Feature Request
description: Suggest an improvement or new feature
title: "[Feature]: "
labels: ["enhancement"]

body:
  - type: markdown
    attributes:
      value: "Thanks for suggesting an improvement!"
  
  - type: textarea
    attributes:
      label: Problem Statement
      description: Describe the problem this feature would solve
      placeholder: "Is your feature request related to a problem? Ex. I'm frustrated when..."
    validations:
      required: true
  
  - type: textarea
    attributes:
      label: Proposed Solution
      description: Describe the solution you'd like
      placeholder: "Describe your feature idea..."
    validations:
      required: true
  
  - type: textarea
    attributes:
      label: Alternative Solutions
      description: Have you considered alternative solutions?
      placeholder: "Describe alternatives you've considered..."
  
  - type: textarea
    attributes:
      label: Additional Context
      description: Add any other context or screenshots
