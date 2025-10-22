# libboost
set(BOOST_VERSION "1.82.0")
set(BOOST_PREFIX "${CMAKE_CURRENT_BINARY_DIR}/libboost")
set(TAR_DECOMP_OPTS "--bzip2 -xf")

string(REPLACE "." "_" BOOST_VERSION_INFILE "${BOOST_VERSION}")

include(ExternalProject)
if(BUILD_SHARED_LIBS)
  if(ENABLE_UNIT_TESTS)
    ExternalProject_Add(libboost
      URL https://archives.boost.io/release/${BOOST_VERSION}/source/boost_${BOOST_VERSION_INFILE}.tar.bz2
      BUILD_IN_SOURCE 1
      CONFIGURE_COMMAND ./bootstrap.sh --prefix=${BOOST_PREFIX}
      BUILD_COMMAND ./b2 install --with-regex --with-filesystem link=shared
      INSTALL_COMMAND ldconfig ${BOOST_PREFIX}/lib)

    set(LIBBOOST_FILESYSTEM ${BOOST_PREFIX}/lib/libboost_filesystem.so CACHE INTERNAL "libboost filesystem")
    set(LIBBOOST_REGEX ${BOOST_PREFIX}/lib/libboost_regex.so CACHE INTERNAL "libboost regex")
  else()
    file(COPY ${CMAKE_CURRENT_SOURCE_DIR}/libboost/ DESTINATION ${BOOST_PREFIX}/include/boost)
    add_custom_target(libboost)
  endif(${ENABLE_UNIT_TESTS})
else()
  if(ENABLE_DEP_BUILD)
    ExternalProject_Add(libboost
      URL https://archives.boost.io/release/${BOOST_VERSION}/source/boost_${BOOST_VERSION_INFILE}.tar.bz2
      BUILD_IN_SOURCE 1
      CONFIGURE_COMMAND ./bootstrap.sh --prefix=${BOOST_PREFIX}
      BUILD_COMMAND ./b2 install --with-regex --with-filesystem link=static
      INSTALL_COMMAND true)
  
    set(LIBBOOST_FILESYSTEM ${BOOST_PREFIX}/lib/libboost_filesystem.a CACHE INTERNAL "libboost filesystem")
    set(LIBBOOST_REGEX ${BOOST_PREFIX}/lib/libboost_regex.a CACHE INTERNAL "libboost regex")
  else()
    file(COPY ${CMAKE_CURRENT_SOURCE_DIR}/libboost/ DESTINATION ${BOOST_PREFIX}/include/boost)
    add_custom_target(libboost)
  endif(ENABLE_DEP_BUILD)
endif(BUILD_SHARED_LIBS)

set(LIBBOOST_INCLUDE_DIR ${BOOST_PREFIX}/include PARENT_SCOPE)
