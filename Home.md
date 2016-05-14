## R2 plan

1. vcdMaker
	1. Refactoring.
	2. Linux port
                - Compile warning-free with GCC.
                - **Use CMake for everything.**
	3. New features
		- Add line counter signal.
		- Module for reading VCD files.
		- Merging VCD files - merging mechanism and the CLI extension.
		- Maybe? Batch script for the automatic download and installation of the GtkWave.
2. Documentation
	1. Update - new features.
3. Windows installer
	1. Update.
	2. Change icon to vcdMaker.
        3. **Remove hand written installer. Use CMake CPack WiX generator.**
4. Demo
	1. Update mbed applications so as to present the merging feature - two boards needed.
5. Video
	1. Introduction to the next release.
	2. Line counting demo.
	3. Merging demo.
6. WWW
	1. Update release information.
	2. Create 'Links' section.
	3. Update Video section.
	4. Maybe? 'Team' section.
