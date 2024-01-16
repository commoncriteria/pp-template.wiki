16 January 2024

CC:2022 Part 1:
> 8.3 Dependencies between components
> Dependencies may exist between components. Dependencies arise when a component is not self-
> sufficient and relies upon the presence of another component to provide security functionality or
> assurance.
> The functional components in CC Part 2 typically have dependencies on other functional
> components. Some of the assurance components in CC Part 3 also have dependencies, which in
> turn, may have dependencies on other CC Part 3 components.
> CC Part 2 dependencies on CC Part 3 components may also be defined. Extended
> functional/assurance components may define dependencies similarly.
> Component dependency descriptions are determined by consulting the component definitions
> given in CC Part 2, CC Part 3, or the extended components definition. In order to ensure
> completeness of the TOE security requirements, dependencies should be satisfied when
> requirements based on components with dependencies are incorporated into PPs, PP-Modules,
> packages or STs. Dependencies should also be considered when constructing packages, i.e. if
> component A has a dependency on component B, this means that whenever a PP, PP-Module,
> package or ST contains a security requirement based on component A, the PP, PP-Module,
> package or ST shall also contain one of:
> a) a security requirement based on component B; or
> b) a security requirement based on a component that is hierarchically higher than B; or
> c) a justification why the PP, PP-Module, package or ST does not contain a security requirement
> based on component B.
> In cases a) and b), when a security requirement is included because of a dependency, it can be
> necessary to complete operations (assignment, iteration, refinement, selection) on that security
> requirement in a particular manner to make sure that it actually satisfies the dependency.
> In case c), the justification that a security requirement is not included should address either:
> — why the dependency is not necessary or useful; or
> — that the dependency has been addressed by the operational environment of the TOE, in which
> case the justification should describe how the security objectives for the operational
> environment address this dependency; or
> — that the dependency has been addressed by the other SFRs in some other manner (e.g.
> extended SFRs, combinations of SFRs).

