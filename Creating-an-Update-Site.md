To create an update site:
- Set the `org.eclipse.jdt.core` plugin's version to `3.23.0.vfsc4j_X_Y_Z-qualifier`. `qualifier` will be replaced by `YYYYMMDDHHmm` at build time.
- Clone `https://git.eclipse.org/r/cbi/org.eclipse.license.git` and import project `org.eclipse.license`.
- Clone `https://git.eclipse.org/r/jdt/eclipse.jdt.git`, check out tag `R4_17`, and import feature project `org.eclipse.jdt-feature`. Set the feature's version to `3.18.500.vfsc4j_X_Y_Z`
- Create an update site project, add the JDT feature, and choose Build All.
- Upload `artifacts.jar`, `content.jar`, and the `features` and `plugins` directories to a webserver. (You need only upload the plugins that are not part of the Eclipse distribution, i.e. the plugins whose name includes `fsc4j`.)

Note: when rebuilding the update site, be sure to first remove the existing build outputs (`artifacts.jar`, `content.jar`, `features/`, `plugins/`); if you do not, the new outputs will be *added* to the existing ones.

To upload to Bintray, first create a new version of the `org.eclipse.jdt_fsc4j` and `org.eclipse.jdt.core_fsc4j` packages in the Bintray UI and then:
```
BINTRAY_USERNAME=<your username>
BINTRAY_API_KEY=<Copy/paste key from BinTray -> Edit Profile -> API Key>
FSC4J_VERSION=0_3_0
PLUGIN_QUALIFIER=202009202242
PLUGIN_PATH=plugins/org.eclipse.jdt.core_3.23.0.vfsc4j_${FSC4J_VERSION}-${PLUGIN_QUALIFIER}.jar
FEATURE_PATH=features/org.eclipse.jdt_3.18.500.vfsc4j_$FSC4J_VERSION.jar
curl -T $PLUGIN_PATH -u$BINTRAY_USERNAME:$BINTRAY_API_KEY https://api.bintray.com/content/fsc4j/fsc4j/org.eclipse.jdt.core_fsc4j/$FSC4J_VERSION/$PLUGIN_PATH
curl -T $FEATURE_PATH -u$BINTRAY_USERNAME:$BINTRAY_API_KEY https://api.bintray.com/content/fsc4j/fsc4j/org.eclipse.jdt_fsc4j/$FSC4J_VERSION/$FEATURE_PATH
curl -T artifacts.jar -u$BINTRAY_USERNAME:$BINTRAY_API_KEY https://api.bintray.com/content/fsc4j/fsc4j/artifacts.jar
curl -T content.jar -u$BINTRAY_USERNAME:$BINTRAY_API_KEY https://api.bintray.com/content/fsc4j/fsc4j/content.jar
```