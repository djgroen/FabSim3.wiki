This is the wiki for FabSim3. 

This wiki is a project in progress, and more examples + troubleshooting tips should be added here over time.

[[Agenda for every dev team meeting]]

[[Minutes from all previous meetings]]

[[Troubleshooting FabSim3]]

[[FabSim3 Design Document]]

## Development and testing process

### Proposing changes to the code-base

We use the [[Github Work Flow|https://guides.github.com/introduction/flow/]]. Here is a summary:

1. Clone the repository (if you don't have write access to the FabSIm3 repository fork it first and clone your fork instead):

`git clone https://github.com/djgroen/FabSim3.git`

2. Create a branch for your changes, name it descriptively:

`git checkout -b my_branch`

3. Commit changes to your branch.

`git commit -am "A descriptive message describing all the changes what I've done"`

4. Push changes (either to your fork or to the main repository if you have access):

`git push -u origin my_branch`

5. Create a pull request and explain what you've done and why. Look under the "Pull Requests" tab in the main GitHub page.

### Testing

Tests go under test/ subdirectory. See examples in there. We use the [[py.test|https://docs.pytest.org/en/latest/]] framework which is very straightforward and does not require any boiler plate.

#### How to run the FabSim3 tests:
Type
`python -m pytest tests/`