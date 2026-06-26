name: Bug Report
description: Report a bug you encountered
title: "[Bug]: "
labels: ["bug"]

body:
  - type: markdown
    attributes:
      value: "Thanks for reporting a bug! Please provide as much detail as possible."
  
  - type: input
    attributes:
      label: Python Version
      placeholder: "e.g., 3.9.0"
    validations:
      required: true
  
  - type: input
    attributes:
      label: OS
      placeholder: "e.g., macOS 12.0, Windows 10, Ubuntu 20.04"
    validations:
      required: true
  
  - type: textarea
    attributes:
      label: Description
      description: Clearly describe the bug
      placeholder: "What went wrong?"
    validations:
      required: true
  
  - type: textarea
    attributes:
      label: Steps to Reproduce
      description: Steps to reproduce the bug
      placeholder: |
        1. Open notebook...
        2. Run cell...
        3. See error...
    validations:
      required: true
  
  - type: textarea
    attributes:
      label: Expected Behavior
      description: What should have happened?
    validations:
      required: true
  
  - type: textarea
    attributes:
      label: Actual Behavior
      description: What actually happened?
      placeholder: "Error message, unexpected output, etc."
    validations:
      required: true
  
  - type: textarea
    attributes:
      label: Additional Context
      description: Any other context about the problem
