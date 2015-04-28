```gradle
task fatJar(type: Jar, dependsOn: test) {
    baseName = project.name + '-with-dependencies'

    manifest {
        attributes 'Implementation-Title': 'Fermat Cloud Server Jar Prototype', 
                   'Implementation-Version': version,
                   'Main-Class': 'com.bitdubai.fermat_p2p_plugin.layer._9_communication.cloud_server.developer.bitdubai.version_1.runners.SimpleRunner'
    }

    from {
        configurations.compile.collect {
            it.isDirectory() ? it : zipTree(it)
        }
    }

    with jar
}
```
