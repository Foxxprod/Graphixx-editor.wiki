# Masks and effects

## Masks

A mask limits the visible area of an element (or of a whole group) to the surface of a shape: rectangle, ellipse or path.

![A feathered reveal mask](images/mask_reveal.png)

### Creating a mask

- **Layer › Add Rectangle Mask** / **Add Ellipse Mask**: creates the shape and applies it to the selected elements.
- **Layer › Use Selected Shape as Mask**: select the shape last; it masks the other selected elements.
- Or, in the Inspector's **Layer** section, pick the shape in **Mask**.

The mask shape is not rendered. It shows as a dashed outline on the canvas (**View › Mask Outlines**). You select it by clicking inside it when it is already selected, or on its outline, and it moves like any element. **Animate it** (position, scale…) to build reveals: a mask whose *Scale X* goes from 0 to 100 % uncovers a text from left to right.

<img src="images/layers_masks.png" alt="Mask icons in Layers" width="280">

In the Layers panel:
- the **orange** icon marks a mask shape;
- the **blue** icon marks a masked layer;
- the **invert** icon marks an inverted mask.

### Inverting

- The **Invert (hide inside)** box in the **Layer** section hides the element *inside* the shape instead of revealing it.
- **Layer › Invert Mask** does the same from the menu. When the mask shape is selected, every element it masks is inverted.

### Feathered edges

<img src="images/inspector_mask.png" align="right" alt="Mask edge settings" width="300">

In the **Mask edge** section of the mask shape:
- **Mask feather**: the width of the opacity ramp on the edge (0 = hard edge);
- **Mask expand**: grows (positive value) or shrinks (negative value) the masked area before feathering.

Both settings can be animated.

> On a masked **group**, the editor currently shows a hard edge. The exported template does apply the feathered edge.

<br clear="right">

## Filters

**Filters** section:
- **Blur**;
- **Brightness**, **Contrast**, **Saturate**;
- **Grayscale**, **Sepia**, **Invert**;
- **Hue**: hue rotation.

They can all be animated, and the editor shows them exactly as the template does. For example, a blur going from 20 to 0 px during the entrance gives a focus-pull effect.

## Drop shadow

**Shadow** section: colour (with transparency), X / Y offset and blur. The shadow follows the real shape of the element, transparency included: a PNG logo casts the shadow of its silhouette, not of its rectangle.

## The *Shine* reflection

<img src="images/inspector_shine.png" align="right" alt="Shine settings" width="300">

**Shine** sweeps a light reflection over the visible parts of an image (logo, trophy…), never over the transparency. It is in the **Shine** section of images, image sequences and Image Loaders:

- **Shine progress**: the position of the reflection, from 0 to 100 %. Animate it to make it sweep.
- **Shine angle**: the slant.
- **Shine width** and **Shine softness**: the width and softness of the band.
- **Shine intensity**, **Shine color** and **Shine blend**: the strength, colour and blend mode of the reflection.

<br clear="right">

## Blend modes

**Appearance › Blend** offers `multiply`, `screen`, `overlay`, `soft-light`, `difference`, etc. Use them, for example, to blend a texture into a background.
