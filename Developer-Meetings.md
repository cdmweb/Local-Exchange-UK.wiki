We shall endeavour to keep this page updated with a running record of the outcomes of developer meetings between Rob and Chris as and when they occur. These records will help us to remain focused on our agenda regarding the ongoing development of the Local Exchange software - by publishing these here we also hope to keep others informed of the progress we are making with regards to this...

**07/04/12 - Developer Meeting, Present: Rob, Chris**

1. PHP5/PEAR compatibility: We decided that our priority should be ensuring that the current UK Local Exchange software is PHP5 compatible. We considered using existing PHP4-to-PHP5 conversion software. The current version '2.0 ML (Multi-Lingual)' seems to run fine under PHP5 during basic tests, but there is concern that we have yet to test it in enough depth to be certain. We decided that a more pressing concern was the fact that the software uses very out-of-date PEAR libraries, some of which have since been deprecated (e.g. HTML_Common, HTML_QuickForm) - it would be nice to make this software compatible with the latest PEAR libraries but these are currently in Alpha state and doing this would involve quite a comprehensive rewrite of the code... Would the ideal be to ultimately move the Local Exchange software away from PEAR dependencies??

2. Version 2.0 ML (MultiLingual) concerns: The Local Exchange software has now been updated to version 2.0 (ML), which is basically version 1.0.1 updated with all the multilingual enhancements as they exist in Leif Arne's 'beforegettext' archive of the code. We discussed whether we really want or need the multilingual capabilities for the UK version - the concern here is twofold: firstly, the existing method being used involves pre-loading the language files with every page request, which may introduce unnecessary overhead (we discussed part of the original design philosophy for the LETS software being that it was to be kept as simple as possible whilst being functional). The second and most pressing concern is that during the process of introducing the multilingual capabilities a number of bugs may have been introduced to the code (see the following point 3). We discussed feeling torn because we recognise and appreciate a number of other improvements and bug fixes that have been added to the code along with these multilingual capabilities - it would be a shame for us not to incorporate these into our own code.

3. Bug identified by Leif Arne (On contact form: "Message text does not display if CC is not set"): We tested this and was able to replicate the bug on our multilingual version, thus confirming that it was introduced by the addition of the multilingual code. Our thanks go to Leif who has already fixed this issue and provided a patch for the file concerned (email.php). 

-- ACTION: Chris to apply Leif's patch for email.php in our version 2.0 archives (standalone install and upgrade path)

4. GetText: We read Leif's plans for introducing GetText and are excited about ultimately incorporating his work into our own code. GetText looks like a far more elegant way of achieving multilingual capabilities than the current method that is being used.

-- ACTION: Chris to update the GitHub repository with the latest version 2.0 code.


     

 

 