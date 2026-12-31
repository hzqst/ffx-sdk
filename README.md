# ffx-sdk

The part of the [AMD FSR SDK](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK) (FidelityFX API) that is needed
to build and ship an application using AMD FSR Upscaling, with a CMake wrapper.

- SDK version: [v2.4.0](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK/releases/tag/v2.4.0)
- AMD FSR Upscaling 4.1.2, with FSR 3.1.6 and FSR 2 for hardware that does not support FSR 4
- Windows x64, Direct3D 12 and Vulkan

The files under `Kits/` are unmodified copies and keep the directory layout of the SDK, because the headers include each
other by relative path. The DLLs are the binaries signed by AMD.

## Usage

```cmake
include(FetchContent)
FetchContent_Declare(ffx-sdk
    GIT_REPOSITORY https://github.com/hzqst/ffx-sdk.git
    GIT_TAG        <commit>
)
FetchContent_MakeAvailable(ffx-sdk)

target_link_libraries(MyApp PRIVATE FFX-Headers)
copy_ffx_upscaler_dlls(MyApp dx12 vk)
```

Load `amd_fidelityfx_loader_dx12.dll` or `amd_fidelityfx_loader_vk.dll` at run time with `LoadLibrary`. The loader looks
for the matching `amd_fidelityfx_upscaler_*.dll` next to the executable, then next to itself.

`ffx_api_dx12.h` and `ffx_api_vk.h` define types of the same name differently, so do not include both in one source file.

## Updating

Replace the files under `Kits/` with those of the new SDK tag, copy its `docs/license.md` to `LICENSE.md`, and update
`FFX_SDK_VERSION` in `CMakeLists.txt` and the versions above.

## License

See [LICENSE.md](LICENSE.md), the license file of the AMD FSR SDK. It lists the headers and DLLs in this repository under
the MIT license.
