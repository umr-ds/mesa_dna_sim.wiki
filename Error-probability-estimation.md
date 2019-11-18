The web interface allows the creation of error probability functions for the GC content, length of homopolymers and repeating subsequences by click
and drag manipulation of a graph (Figure 2). The vertical positioning (and the horizontal positioning if the "Allow drag along X-Axis" option is enabled)
of each point of the graph can be adjusted. Adding, modifying and deleting points is achieved by specifying the X-value of the point and activating the
desired function. It is also possible to change the vertical position of multiple points.
The GC error function is applied to (I) the complete query sequence and (II) separately to sequence windows of a user-defined length. Windowed GC
evaluation can be used to identify oligos with a highly deviating GC content, while the GC content of the complete Sequence can be used to asses the
probability of successful PCR amplification and insertion into host organisms. Specific evaluation window sizes can also be used for the identification
of repeating subsequences, while homopolymer occurrence is assessed for the complete sequence. These evaluations allow the identification of primary
structures that increase the probability of polymerase slippage and secondary structure formation.
The undesired motifs sub-menu contains DNA motifs that are commonly used for cloning or have biological relevance that could hinder the cloning
process and with pre-defined error probabilities and descriptions. The user can adjust the error probability or turn off the evaluation for each motif. It is
also possible to add user-defined undesired motifs with custom error probabilities and descriptions. Custom undesired DNA motifs can be saved in the
user profile for subsequent evaluations. To make a specific motif available for all users of the application, a request for validation can be performed. The
validation process involves biologists reviewing each request if (I) the motif has biological relevance (II) the motif and the description match. A validation
request can be sent by the press of a button in the simulation settings page.
The prediction of secondary structures is achieved using the RNAStructure (Reuter and Mathews, 2010) API. Users can define the temperature at
which the prediction should be carried out. The predicted secondary structure with the highest probability is shown as dot-bracket notation, in which each base is represented by a character. Dots represent unpaired bases. An open parenthesis represents a base that is paired to another base ahead of it, while
a closed parenthesis represents a base that is paired to another base behind it. It is also possible to download the predicted secondary structure as SVG
image, PS image, PDF image, CT file, DOT file or PFS distribution file.

