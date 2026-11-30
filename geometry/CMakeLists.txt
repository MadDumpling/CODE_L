add_library(code_l_geometry)

target_sources(code_l_geometry PRIVATE
    Point3.cpp
    Vector3.cpp
    Matrix4.cpp
    Ray3.cpp
)

target_include_directories(code_l_geometry
    PUBLIC include
)

target_link_libraries(code_l_geometry
    PUBLIC Eigen3::Eigen
)