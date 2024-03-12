
# Happy Hare Wiki
<p align="center">
  <img src="https://github.com/moggieuk/Happy-Hare/blob/main/doc/happy_hare_logo.jpg" alt='Happy Hare KlipperScreen' width='30%'>
  <h1 align="center">Happy Hare</h1>
</p>

### Documentation and basic walkthrough for successfully setting up your MMU.
This wiki serves to provide a logical set of instructions and FAQs to help you delve into the wonderful world of multi-material printing controlled by the extensive software suite Happy Hare.
### Organization
The Wiki is organized to be as organic in nature as possible. The goal is to help you go step by step from having the MMU hardware built to a fully functioning setup. Since Happy Hare is intended to work for multiple MMUs, please consult the respective resources for hardware sourcing, building, and printed parts requirements.
- *Here could be a bulleted list of links to the popular MMUs which HH supports*  

General overview of the configuration and setup process:
```mermaid
flowchart  LR
	A[Fully Built ERCF]  -->  B
	B([Software Installation](https://github.com/moggieuk/Happy-Hare/tree/main?tab=readme-ov-file#---installation))  -->  C
	C(Configuration Files Setup)  -->  D
	D([Hardware Calibration](https://github.com/moggieuk/Happy-Hare/blob/main/doc/hardware_config.md))  -->  E
	E([Slicer Setup](https://github.com/moggieuk/Happy-Hare/blob/main/doc/slicer_setup.md))  -->  F
	F(Final Setup)  -->  G(Process Tuning)
	F  -->  H(Blobifier)
	F  -->  I(EREC)
	F  -->  J([Macro Customization](https://github.com/moggieuk/Happy-Hare/blob/main/doc/macro_customization.md))
	```
