---
layout: project
title: Variable Height LIM Mount
description: Project for Cornell Hyperloop
season: Fall
year: 2026
technologies: [SolidWorks, ANSYS, 3D Printing, Machining]
image: /assets/images/LIM-Mount-Ansys-FOS.png
---

Cornell Hyperloop's pod uses a linear induction motor (LIM) for propulsion. I redesigned the LIM mounting hardware so the motor can be adjusted relative to the track, serviced easily, and cooled.

## Mount Design

![LIM mount CAD]({{ "/assets/images/LIM-Mount-CAD.png" | relative_url }}){: .inline-image-r style="width: 350px"}

- **Variable height from track**, so the air gap can be tuned
- **Gaps left for cooling integration**
- **Plastic cover** to protect the LIM
- **Mounted on the bottom rungs of the chassis**

## LIM Cover with Access Port

![LIM cover CAD]({{ "/assets/images/LIM-Cover-CAD.png" | relative_url }}){: .inline-image-r style="width: 350px"}

- Thin, heat-resistant plastic cover protects the LIM
- Removable, so the LIM can be serviced without removing the bolts that hold the metal sheets together
- LIM teeth sit in grooves in the bottom plate
- **Open issue:** we don't have a 3D printer large enough to print it, so I'm weighing outsourcing against a modular design

## ANSYS Results

![ANSYS safety factor]({{ "/assets/images/LIM-Mount-Ansys-FOS.png" | relative_url }})

I simulated gravity plus a 150 lb load representing propulsion force. The **minimum factor of safety is 6**, which gave me enough confidence to move to manufacturing.

## Next Steps

1. Update BOM: confirm what we have in the ELL vs. what to order, and finalize the cover material and print method
2. Order materials the week we return in the spring
3. Manufacture
4. Assemble
5. Test
6. Integrate
7. Report