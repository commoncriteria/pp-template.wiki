16 January 2024

The Common Criteria defines selection-based SFRs as SFRs that are claimed in the ST dependent on a selection elsewhere in the document. 

> A PP, PP-Module or package may define a set of security functional components and/or SFRs
> called selection-based SFRs. This set of components and/or SFRs is associated with a selection
> made in another component and/or SFRs in the PP, PP-Module or package. The related selection-
> based components and/or SFRs shall be included in a PP, PP-Module, package or ST if:
> — a selection choice identified in the PP, PP-Module or package indicates that it has an
> associated selection-based SFR;
> — that selection is made by the author.

The NIAP XML allows a little more flexibility in specifying selection-based requirements. Their inclusion may depend not only on selections in another component, but also on use-cases selected by the ST Author, or by inclusion of another SFR. For example, you can make inclusion of FCS_COP.1/Hash dependent on inclusion FCS_COP.1/KeyedHash. That is, if FCS_COP.1/KeyedHash is claimed, then FCS_COP.1/Hash must also be claimed. This is really just shorthand for making both SFRs dependent on the same selection. 

Selection-based Requirements specified in a Protection Profile or Functional Package automatically appear in Appendix B of the document.

The same is true for Selection-based Requirements defined in the main body of a PP-Module. Selection-based Requirements defined in the Additional SFRs section under a Base PP in a PP-Module appear in the same Additional SFRs section with a header indicating that the SFR is selection-based along with its conditions for inclusion.

For more on the various types of requirements, see 
* [Classifying SFRs as Mandatory, Selection‐based, etc.](https://github.com/commoncriteria/pp-template/wiki/Classifying-SFRs-as-Mandatory,-Selection%E2%80%90based,-etc.)
