# Adding new assets

Because the C++ standards committee has completely dropped the ball on `std::embed`, RCalc's SCons build system has been designed to embed binary assets as a `constexpr const std::array<unsigned char, N>`, allowing for safe access to the data and its size.

To use an asset, place it in the `assets/embed` directory, for example: `assets/embed/my_font.ttf`.

At build time, a header in `assets` will be generated containing the embedded data. The name of the header will be the name of the file with the suffix `.gen.h` appended, for example: `assets/my_font.ttf.gen.h`.

Anywhere you need to use this asset, include the generated header. The `std::array` will be in the namespace `RCalc::Assets`, and the name will be the name of the file, lowercased, with any character that isn't an ascii letter or number replaced with an underscore. For example: `RCalc::Assets::my_font_ttf`.