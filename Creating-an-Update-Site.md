To create an update site:
- Set the `org.eclipse.jdt.core` plugin's version to `3.23.0.vfsc4j_X_Y_Z-qualifier`. `qualifier` will be replaced by `YYYYMMDDHHmm` at build time.
- Clone `https://git.eclipse.org/r/cbi/org.eclipse.license.git` and import project `org.eclipse.license`.
- Clone `https://git.eclipse.org/r/jdt/eclipse.jdt.git`, check out tag `R4_17`, and import feature project `org.eclipse.jdt-feature`. Set the feature's version to `3.18.500.vfsc4j_X_Y_Z`
- Create an update site project, add the JDT feature, and choose Build All.
- Upload `artifacts.jar`, `content.jar`, and the `features` and `plugins` directories to a webserver. (You need only upload the plugins that are not part of the Eclipse distribution, i.e. the plugins whose name includes `fsc4j`.)

Note: when rebuilding the update site, be sure to first remove the existing build outputs (`artifacts.jar`, `content.jar`, `features/`, `plugins/`); if you do not, the new outputs will be *added* to the existing ones.

## Troubleshooting

If you get errors when migrating FSC4J to a new Eclipse version, first check carefully that you did not accidentally skip any commits.

If you get a `logs.zip` file in the update site project, this means that the build failed. Open the zip to see the error message. If it complains about the compliance Java version being different from the target Java version, set JDK 11 as the default JRE in Eclipse -> Java -> Installed JREs, create a new workspace, import the plugin and feature projects into it, create a new update site project, and build it. It should now work.