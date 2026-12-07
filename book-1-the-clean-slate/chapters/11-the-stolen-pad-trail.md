---
chapter_number: 11
title: The Stolen Pad Trail
pov: Gemma Lewis
tone: Investigative Thriller
heat_level: 1
status: draft
published: false
active_secrets:
- SEC-01
- SEC-06
---

# Chapter 11: The Stolen Pad Trail
The digital spine of the National Health Service had no memory for guilt, but it was fanatically obedient to sequential time.

At seven-fifteen on Thursday morning, forty-five minutes before the front security shutters of Oakridge Health Centre rattled upward, Gemma Lewis sat locked inside the server annex behind the main reception desk. The annex was four feet wide by eight feet deep, windowless, smelling of heated copper, ozone, and dry paper dust. A high-density rack of network switches hummed behind a perforated steel door, pulsing rhythmically with tiny amber and green LEDs.

On the desk before her sat a dual-monitor terminal connected directly to the practice’s EMIS Web database and the regional Electronic Prescription Service (EPS) tracker.

Beside her keyboard rested the cloth-bound black surveyor’s notebook Artie Pendelton had slid across his mahogany table yesterday afternoon, and the high-resolution photographs from Roger Sterling’s golf club locker stored on her encrypted phone drive.

Beneath her charcoal tailored trousers and ivory silk blouse, the emerald plunge bodysuit was becoming a second skin—a tight, electric corset of twenty-two-momme satin that reminded her ribcage of its own contour with every breath. For eight years, suburban motherhood had dulled her sensory processing to a grey, low-voltage hum. Now, in the quiet of the server annex, her AuDHD brain was operating at absolute, frictionless velocity.

Her fingers flicked across the mechanical keys, pulling up the master transaction register for the four hundred serialized FP10 blanks that had been sliced from Carton Three: B-905400 through B-905799.

Dr. Julian Vance had signed the retrospective T28 destruction manifest on Tuesday under her direct, unyielding command. On paper, those four hundred green leaves were officially pulverized, dissolved, and incinerated under NHS waste protocols.

But paper was an illusion. The Crown’s digital spine did not care what a senior partner scribbled in a local destruction folder; if a physical FP10 form carrying that serial range was presented at a registered pharmacy anywhere in the United Kingdom, the dispensing optical scanner would read the micro-barcode, validate the practice prescribing code, and log the transaction in the national tracker within ninety seconds.

Gemma entered the query string into the EPS regional exceptions monitor:

SELECT * FROM EPS_DISPENSED_AUDIT WHERE SERIAL_NUM BETWEEN 'B-905400' AND 'B-905799'

The cursor blinked three times.

A red alert banner flashed across the primary monitor:

RECORDS IDENTIFIED: 14

Gemma stopped breathing. Her gaze locked onto the table of results.

Fourteen forms out of the four hundred had been physically run through pharmacy scanners across the West Midlands over the past twenty-one days.

She leaned forward, her eyes rapidly scanning the columns: Date, Time, Dispensing Location, Prescribed Substance, Prescriber Code.

Every single one of the fourteen forms had been presented between eight p.m. and ten-thirty p.m.—outside ordinary clinical hours, during the late-night pharmacy shift.

The dispensing locations were clustered with terrifying precision: four in a late-night chemist on the Stratford Road in Sparkbrook; five in an independent pharmacy on the Soho Road in Handsworth; and five in a commercial retail counter on Digbeth High Street, two hundred yards from the Grand Union Canal Basin.

And the prescribed items were unvarying:

Oxycodone Hydrochloride 20mg Prolonged-Release Tablets (Quantity: 112).
Alprazolam 1mg Tablets (Quantity: 84).
Diamorphine 10mg Ampoules (Quantity: 10).

Street narcotics. High-potency opioids and benzodiazepines, requisitioned on genuine Crown watermarked stationery bearing the Oakridge Health Centre six-digit prescribing identifier. At illicit street rates, those fourteen slips had liquidated sixty-five thousand pounds of pharmaceutical-grade stock into the Birmingham night economy.

Gemma reached for the mouse, pulling up the high-resolution scanned facsimile of the first prescription: Form B-905402, dispensed in Sparkbrook on October twenty-ninth.

The image filled the screen.

The prescriber signature scrawled across the bottom box was an illegible loop of blue ink. To a busy dispensing technician working a night window, it looked identical to Julian Vance’s impatient aristocratic signature.

Gemma leaned closer to the monitor, her brow furrowing.

Her AuDHD hyperfocus picked apart the stroke dynamics with forensic clarity. The pen had not moved with Vance’s fluid, arrogant velocity—the stroke that swept downward and slashed across the date line like a riding whip.

This signature had four micro-hesitations. The loop on the J had a slight tremor, and the terminal cross-stroke was executed with a light, tentative pressure that dragged across the green watermark.

It was a forgery. A practiced, tracing-box forgery.

Gemma minimized the image and opened the second screen: the internal EMIS Web user audit log.

Whenever a physical FP10 form was fed through a printer inside Oakridge Health Centre, the local clinical system generated an automated background entry recording the terminal ID, the staff login, and the timestamp.

Gemma entered the date and time of the Sparkbrook slip: October 29, 17:42.

The user log materialized:

Terminal ID: REC-04 (Reception Desk South)
User Login: TR-RELIEF-02 (Davies, T.)

Gemma froze, her hand hovering over the mouse.

TR-RELIEF-02.

It was a temporary relief login assigned to casual administrative staff brought in to cover evening flu vaccination clinics and weekend telephone surges.

And the name on the account wasn't Vance. It wasn't Chloe Bennett.

It was Tanya Davies.

Gemma’s pulse gave a violent, sickening lurch.

Davies.

Her mind raced back through the personnel files. Tanya Davies. A twenty-eight-year-old administrative temp supplied through an agency in Edgbaston three months ago. A girl with peroxide-blonde hair, long acrylic nails, expensive designer trainers, and a sharp, bored expression who had worked the evening reception desk three nights a week during October.

Gemma had assumed the surname was a coincidence. In the West Midlands, Davies was as common as brick dust.

She opened the secure personnel database, pulling up Tanya Davies’s employment registration file: bank details, emergency contacts, National Insurance number.

Gemma’s gaze dropped to the emergency contact box.

Name: Mark Davies.
Relationship: Brother.
Address: 14 Highfield Crescent, Castle Bromwich.

Castle Bromwich. The post-war avenue where Mark’s parents had lived.

The room seemed to tilt on its axis.

Gemma gripped the edge of the desk, her breath catching in her throat.

Tanya wasn't a random temp. Tanya was Mark’s younger sister—the troubled, estranged sister Mark claimed lived in Spain, the sister whose name had not been spoken at their Sunday dinner table for five years.

Mark had placed his own sister inside the surgery.

He hadn't placed her there to answer phones; he had placed her there to harvest stationery. While Dr. Vance was sweating over his missing temazepam and Roger Sterling’s blackmail threats, Tanya had been sitting at Reception Desk South with a master key fob, slicing pads out of Carton Three and printing forged serial slips for the Hollis Syndicate.

Lumina accounts are flagged, the burner phone in Mark’s overcoat had flashed on Sunday morning. Trent is getting sloppy with the nurse's contract. Meet Darren at the Digbeth lockup, 21:00 sharp. Bring the paper ledgers.

Mark wasn't just the accountant for Darren Hollis. Mark was the architect of the supply chain. He had targeted his own fiancée’s workplace, exploiting Gemma’s administrative competence as a shield to run pharmaceutical paper straight into the clubs of Digbeth.

Behind Gemma, the heavy timber door of the server annex clicked.

Gemma reacted on pure instinct. With a single flick of her wrist, she minimized the EPS exceptions monitor, cleared the personnel screen, and brought up the routine morning clinical triage list.

The door swung inward.

Maria Campbell stood in the opening, holding a fresh plastic sack of paper shredding in one hand and her stainless steel vacuum nozzle in the other. Her dark hair was wrapped in a vibrant saffron headscarf, her gold hoop earrings glinting in the doorway.

Maria looked at Gemma’s face—the pale skin, the dilated pupils, the rigid tension in her shoulders—and dropped the vacuum pipe against the doorframe.

"Close the door, Maria," Gemma whispered, her voice trembling with a terrifying, icy vibration. "And lock the latch."

Maria pulled the heavy fire door shut, turning the thumb-turn with a solid thud. She stepped across the narrow space, leaning over Gemma’s shoulder, her eyes instantly scanning the monitor.

"What did you find, manager?" Maria murmured, her Caribbean cadence dropping to a serious, low register.

Gemma pointed to the screen.

"Fourteen blank FP10s from Vance’s missing block have been cashed across Sparkbrook and Digbeth for pharmaceutical-grade diamorphine and oxycodone," Gemma said, her voice shaking with controlled fury. "Fourteen slips. Sixty-five thousand pounds."

Maria sucked teeth—a sharp, percussive sound that echoed off the steel switch cabinets. "Vance?"

"No," Gemma said, turning her chair to look Maria directly in the eye. "Not Vance. Vance stole forty sleeping tablets because he was terrified. The pads were taken from the vault by a relief receptionist using a cloned administrative login."

Gemma opened the personnel file on the left monitor, tapping the photo of Tanya Davies.

"Mark’s sister," Gemma whispered. "Mark put her into this building. He used my surgery, Maria. He used my clinic. He used my name, my registration, and my home to feed Darren Hollis’s late-night clubs."

Maria stared at the screen, her dark eyes widening with a mixture of shock and lethal, unvarnished anger.

"Jesus, Mary, and Joseph," Maria muttered softly. She crossed her arms over her royal blue tabard, her jaw tightening until the muscle ticked. "Mark Davies is a dead man walking."

"He isn't dead yet," Gemma said, her voice dropping into a flat, dangerous monotone. "And neither are we. Because DI Karen Croft is already hunting the batch code. If Croft traces that forged Sparkbrook slip back to this terminal before I dismantle the paper trail, she won't arrest Mark. She’ll arrest me."

Maria leaned in close, resting both hands on the edge of Gemma’s desk.

"Where is Tanya now?" Maria asked.

"Her temp contract ended on Friday," Gemma said, clicking through the electronic clock-in records. "She hasn't been in the building since five o'clock on the day Vance panicked. Her home address is an apartment block near the Custard Factory in Digbeth."

"Digbeth," Maria repeated grimly. "Right in the belly of the beast. Right where Darren Hollis has his offices."

A heavy knock sounded on the annex door.

Three sharp raps, delivered with the firm, unmistakable authority of someone who did not wait for invitations.

Gemma and Maria exchanged a single, electrified glance.

"Gemma?"

The voice came through the acoustic seals—a dry, gravelly Black Country rasp that set every hair on Gemma’s arms standing straight up.

Detective Inspector Karen Croft.

"Gemma, open the door," Croft called out through the timber. "We need to talk about what Roger Sterling left in his safe."

