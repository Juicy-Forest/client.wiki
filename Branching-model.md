## Below, a visualization of the branching model can be found, included in it:

- **Main branch:** for the major releases, only production-ready functional code goes here merged from the release branch.

- **Release branch:** for final testing and staging before merges are made to the main, code here comes from merges from the development branch and should be production-ready.

- **Development branch:** for active development of features, the integration point for all feature work. Code here should be functional but can still contain small errors, these must however be fixed before release branch merges.

- **Feature branches:** branch off of development and are used to work on individual features, they should be titled "feature/feature-name" and merged into only the development branch when completed.

- **Hotfix branches:** when a hotfix has to take place, a branch for this is made titled "hotfix/hotfix-name", in which the issue is resolved. Hotfixes should only take place and be merged on the development branch, if the hotfix is essential to the development of a feature, it should be pulled into that feature after it has been fixed in the development branch. by fixing all issues of the versions of the development branch that are being merged into release, hotfixes won't have to take place on the release or main branches. In exceptional cases where something must be hotfixed in main, this is still possible as seen at the end of the diagram, though this is not preferred.

<img width="959" height="484" alt="image" src="https://github.com/user-attachments/assets/56a495ce-9e12-4503-bd60-a5e90a7fbd02" />
