# Glossary

## Abstract

This data model represents concepts as geometric structures in multi-dimensional spaces. Each conceptual space is composed of quality dimensions that define the axes along which objects can vary. Concepts are represented as regions within these spaces, and linguistic labels provide the mapping between language and geometric representation.

## Conceptual Architecture

### Quality Dimensions

Quality dimensions are the fundamental building blocks of conceptual spaces. Each dimension represents a single quality along which entities can vary. Dimensions can be continuous (like temperature or brightness) or discrete (like number of sides).

Multiple quality dimensions combine to form a conceptual space. The number and nature of dimensions varies by the domain being modeled.

### Quality Domain

A quality domain is a collection of related quality dimensions that together characterize a particular aspect of experience or perception. Domains provide a natural grouping of dimensions that tend to co-vary or be processed together cognitively.

For example, the color domain combines three quality dimensions: hue (the spectrum from red through violet), saturation (the intensity or purity of the color), and brightness (the lightness or darkness). Together, these three dimensions form a complete characterization of color perception, and any specific color can be located as a point within this three-dimensional quality domain.

### Property

A property is a convex region of a domain. For example in the color domain there is a convex region labeled "red" which we call a property of that space. As it turns out convex regions of a conceptual space correspond to adjectives in english.

Examples of properties and the corresponding domain
	•	red, blue → color domain
	•	tall, short → spatial / size domain
	•	heavy, light → weight domain
	•	sweet, bitter → taste domain

### Conceptual Spaces

A conceptual space is a multi-dimensional geometric structure where each dimension represents a quality domain. These spaces provide the geometric framework in which concepts exist. The model supports an arbitrary number of conceptual spaces, each capturing a different domain of variation. Examples might include:

- Color space (hue, saturation, brightness)
- Shape space (curvature, symmetry, sides)
- Taste space (sweetness, bitterness, sourness)
- Spatial location space (latitude, longitude)
- Acoustic space (pitch, loudness, timbre)

Each space defines a JSON schema that governs the structure of values within that space, allowing for both validation and evolution over time through schema versioning.


### Conceptual Space Objects

These are specific points or regions within a conceptual space, representing the geometric coordinates of particular instances. A conceptual space object captures a precise location in the multi-dimensional space defined by its parent conceptual space.

For instance, in a color space, the RGB coordinates (255, 0, 0) would be a conceptual space object representing pure red. In a shape space, coordinates specifying 4 sides, 90-degree angles, and perfect symmetry would represent a square.

### Concepts

Concepts are abstract entities that may be represented across multiple conceptual spaces simultaneously. Unlike conceptual space objects (which are geometric points), concepts serve as anchors that tie together:

1. Geometric representations across one or more spaces
2. Linguistic labels in various languages

A concept like "apple" might connect to points in color space (red, green, yellow regions), shape space (roundness, size), taste space (sweetness, tartness), and texture space (crispness, smoothness).

This multi-space representation reflects the fact that natural concepts typically span multiple perceptual and cognitive domains.
