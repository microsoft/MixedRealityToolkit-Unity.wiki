## Keep Pull Requests Small and Focused

Reviewing large pull requests (PRs) can be a daunting and time-consuming process, especially if the scope is large. With that in mind, please keep PRs as small and as focused (on a single issue) as possible. This will allow reviewers to better understand the change and speed up the approval process.

## Coding Standards

Consistency in code style helps make the code easy to understand and feel like a unified project. Please strive to follow the coding standards to speed the review and acceptance process.

The Mixed Reality Toolkit strives to adhere to the standards based upon the [C# coding conventions].([[Coding Standards]]).


## Use the ObsoleteAttribute to Indicate API Changes

When making an API change, it is important to inform developers using the ObsoleteAttribute. Code that is so marked, should continue to function until such a time as the obsolete functionality is removed. 
The recommended pattern is, when possible, to modify the obsolete version so that it calls into the new code. This allows for existing code to continue working as well as increasing the usage of the new code, prior to removal of the obsolete method.
Where it is not possible (ex: functionality moved to an alternative class, please be sure to set IsError to true.

``` C#
[ObsoleteAttribute(“Please update your code to call NewClass.Method”, true)]
```

As principle, we should always have breaking change document before adding any breaking change. 

## Component vs Monolithic Interfaces

When designing a new feature, it is preferable to provide small, task focused interfaces that can be composited in a concrete implementation. This componentization enables a developer to include only the desired functionality without the requirement of writing stub code for unsupported methods.
