# Tympanic membrane 3D

Interactive 3D model of the ear canal, tympanic membrane and middle ear for teaching in the University of Auckland Master of Audiology (MAud) programme.

**Live site:** https://uoa-maud.github.io/tympanic-membrane-3d/

## What it shows

- **Tympanic membrane:** pars tensa and pars flaccida, malleolar folds, lateral process, handle of malleus, umbo, cone of light, fibrocartilaginous annulus, notch of Rivinus. You can colour the quadrants and pars flaccida, and pull apart the three layers (epidermis, lamina propria with radial and circular fibres, mucosa).
- **Ear canal:** cartilaginous part (with hairs and wax), bony part, isthmus, anterior recess.
- **Middle ear:** mucosa-lined cavity with vessels, promontory, oval and round windows, jugular dome, aditus, Eustachian tube; malleus, incus and stapes, ligaments, chorda tympani, facial nerve, tensor tympani and stapedius.
- **Ossicle detail (optional):** open Labels on the viewer and switch on “Ossicle detail” (under the ossicles group) to label the head, neck, anterior and lateral processes and handle of the malleus; the body, short, long and lenticular processes of the incus; the head, crura and footplate of the stapes; the tensor tympani and stapedius tendons, cochleariform process, pyramidal eminence and the superior malleal and posterior incudal ligaments. These smaller labels hide when they would overlap another label and come back as you zoom in.
- **Views:** overview (cut away, including the lateral attic wall so the malleus head and incus body show), otoscope (clock face, anterior/posterior markers), and looking at the drum from the middle ear. You can switch between right and left ears.
- **Conditions:**
  - small central, subtotal, marginal posterosuperior and attic perforations, each with an approximate % of the pars tensa missing
  - generalised retraction
  - posterosuperior retraction pocket graded by Sadé (I–IV)
  - attic retraction pocket graded by Tos (I–IV, including scutum erosion)
  - acute otitis media (bulging, red drum with pus filling the middle ear) and otitis media with effusion (amber fluid with a fluid level and air bubbles)
  - attic cholesteatoma (keratin sac in the attic, scutum erosion) and congenital cholesteatoma (white mass behind an intact drum)
  - tympanosclerosis, grommet (ventilation tube), otosclerosis with Schwartze’s sign, glomus tympanicum and glomus jugulare (pulsating, “rising sun”)

Tap any structure for a short teaching note with clinical and audiology points. Hover over any part to see its name (handy for the many parts without a label), and hover over an underlined name in a note to highlight that part in 3D; click it to open its note.

**Layout:** the condition and its teaching note stay pinned in the side panel. On the viewer, **Show** chooses how the drum is drawn (Normal, Regions or Layers) and which parts are shown, **Labels** switches label groups on and off; under the condition, **Parts** picks a group and a part, and the ‹ › arrows on the note (or the ← → keys) step through each part in turn without covering the model; the bar along the bottom has drum opacity, layer spacing (in Layers mode) and Reset view.

**Labels** come in groups you can switch on and off: Eardrum (landmarks on the drum and what you can see through it), Middle-ear landmarks, Ossicles, tendons, ligaments & nerves (including the malleal, incudal and annular ligaments, the chorda tympani and the facial nerve), Ossicle detail and Ear canal.

**Sharing a view:** the address bar keeps the whole view in its `#` part: ear, view, condition and grade, which parts are shown, the selected structure, drum opacity, layer spacing and camera angle. “Copy link” copies it, so you can bookmark a view or put it in lecture slides. For example, `#ear=R&view=scope&cond=ret_ps&grade=3` opens a right ear in the otoscope view with a Sadé grade III pocket.

**About:** the About button explains how the model was made and lists the references used for the anatomy, grading scales and audiology points.

## Notes

- A single static `index.html` using three.js 0.160 from jsDelivr. No build step.
- The geometry is a hand-built approximation from standard anatomical descriptions, not a scan. Dimensions are approximately to scale in millimetres. The drum layers are drawn far thicker than they really are (about 0.05–0.1 mm) so they can be seen.
