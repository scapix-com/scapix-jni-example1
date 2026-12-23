find_package(ScapixJNI REQUIRED)
find_package(Java REQUIRED COMPONENTS Development)
include(UseJava)

file(GLOB_RECURSE sources CONFIGURE_DEPENDS "*.java")
source_group(TREE "${CMAKE_CURRENT_SOURCE_DIR}" PREFIX "java" FILES ${sources})

# Java sources of scapix-jni compiled into example1 jar, with their R8 and ProGuard keep rules.

get_target_property(scapix_jni_java_sources scapix::jni SCAPIX_JNI_JAVA_SOURCES)
get_target_property(scapix_jni_proguard_rules scapix::jni SCAPIX_JNI_PROGUARD_RULES)

add_jar(example1_java
  SOURCES ${sources} ${scapix_jni_java_sources}
  RESOURCES NAMESPACE "META-INF/proguard" "${scapix_jni_proguard_rules}"
  MANIFEST ${CMAKE_CURRENT_SOURCE_DIR}/MANIFEST.MF
)
