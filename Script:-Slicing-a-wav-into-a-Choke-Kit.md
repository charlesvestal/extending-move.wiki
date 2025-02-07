Below is an example README in Markdown format:

---

# Generate Kit Preset Bundle

This Python script slices an input WAV file into multiple parts, updates a kit preset template (using the “Choke Kit” template), and packages the updated preset along with the generated samples into a final Ableton preset bundle (`.ablpresetbundle`).

## Features

- **Audio Slicing:** Splits the input WAV file into a specified number of slices (default is 16 slices).  
- **Kit Preset Generation:** Uses the “Choke Kit” template with 16 drum cells.  
- **Sample URI Update:** Updates each drum cell's `deviceData.sampleUri` to point to the corresponding slice file (in the format `Samples/<URI-encoded-filename>`).  
- **Preset Name Default:** If no preset name is provided, the script uses the base name of the input WAV file.  
- **Bundle Creation:** Packages the updated preset (`Preset.ablpreset`) and the newly generated `Samples/` folder into a ZIP archive with the extension `.ablpresetbundle` (named after the preset).  
- **Output Safety:** If output files or folders already exist, the script prompts before deleting them.  
- **Optional Cleanup:** You can choose to keep the intermediate output files by using a command-line flag.

## Requirements

- Python 3.x
- [NumPy](https://numpy.org/)
- [SciPy](https://www.scipy.org/)

Install the dependencies using pip:

```bash
pip install numpy scipy
```

## Usage

Run the script from the command line:

```bash
python3 generate_kit.py <input_wav> [--kit_type "Choke Kit"] [--preset_name "My Kit"] [--num_slices N] [--keep_files]
```

- `<input_wav>`: Path to the input WAV file to be sliced.
- `--kit_type`: Type of kit to generate (currently only `"Choke Kit"` is supported).
- `--preset_name`: Name of the preset. If not provided, the preset name defaults to the base name of the input WAV file.
- `--num_slices`: Number of slices to produce (default: 16).
- `--keep_files`: If specified, the intermediate output files (`Preset.ablpreset` and the `Samples/` folder) will be kept after creating the bundle; otherwise, they are deleted.

### Example

```bash
python3 generate_kit.py input.wav --preset_name "My Awesome Kit" --num_slices 16
```

This command will:

1. Slice `input.wav` into 16 parts saved in a new `Samples/` folder.
2. Generate a kit preset with the name "My Awesome Kit" and update the drum cell sample URIs to point to the corresponding slice files (e.g., `Samples/input_slice_01.wav` with URI encoding applied).
3. Save the updated preset as `Preset.ablpreset`.
4. Bundle `Preset.ablpreset` and the `Samples/` folder into `My Awesome Kit.ablpresetbundle`.
5. Delete the intermediate files unless `--keep_files` is specified.


# Script Contents

``` 
#!/usr/bin/env python3
import os
import json
import argparse
import copy
import shutil
import sys
import numpy as np
from scipy.io import wavfile
from urllib.parse import quote
import zipfile

# ==========================
# 1. KIT TEMPLATE GENERATOR
# ==========================
def generate_choke_kit_template(preset_name):
    """
    Generates a Choke Kit template with 16 drum cell chains.
    Each cell gets a placeholder sampleUri that will be updated later.
    The top-level "name" is set to preset_name.
    Receiving notes are assigned from 36 to 51.
    
    Each drum cell's device has a parameters object that includes:
         "Voice_Envelope_Hold": 60.0
    """
    drum_cells = []
    for i in range(16):
        cell = {
            "name": "",
            "color": 0,
            "devices": [
                {
                    "presetUri": None,
                    "kind": "drumCell",
                    "name": "",
                    "parameters": {"Voice_Envelope_Hold": 60.0},
                    "deviceData": {
                        # Placeholder URI; will be replaced later.
                        "sampleUri": f"ableton:/user-library/Samples/Preset%20Samples/Placeholder_slice_{i+1:02d}.wav"
                    }
                }
            ],
            "mixer": {
                "pan": 0.0,
                "solo-cue": False,
                "speakerOn": True,
                "volume": 0.0,
                "sends": [{"isEnabled": True, "amount": -70.0}]
            },
            "drumZoneSettings": {
                "receivingNote": 36 + i,
                "sendingNote": 60,
                "chokeGroup": 1
            }
        }
        drum_cells.append(cell)
    
    template = {
        "$schema": "http://tech.ableton.com/schema/song/1.4.4/devicePreset.json",
        "kind": "instrumentRack",
        "name": preset_name,  # Use the chosen preset name.
        "lockId": 1001,
        "lockSeal": -973461132,
        "parameters": {
            "Enabled": True,
            "Macro0": 0.0,
            "Macro1": 0.0,
            "Macro2": 0.0,
            "Macro3": 0.0,
            "Macro4": 0.0,
            "Macro5": 0.0,
            "Macro6": 0.0,
            "Macro7": 0.0
        },
        "chains": [
            {
                "name": "",
                "color": 0,
                "devices": [
                    {
                        "presetUri": None,
                        "kind": "drumRack",
                        "name": "",
                        "lockId": 1001,
                        "lockSeal": 830049224,
                        "parameters": {
                            "Enabled": True,
                            "Macro0": 0.0,
                            "Macro1": 0.0,
                            "Macro2": 0.0,
                            "Macro3": 0.0,
                            "Macro4": 0.0,
                            "Macro5": 0.0,
                            "Macro6": 0.0,
                            "Macro7": 0.0
                        },
                        "chains": drum_cells,
                        "returnChains": [
                            {
                                "name": "",
                                "color": 0,
                                "devices": [
                                    {
                                        "presetUri": None,
                                        "kind": "reverb",
                                        "name": "",
                                        "parameters": {},
                                        "deviceData": {}
                                    }
                                ],
                                "mixer": {
                                    "pan": 0.0,
                                    "solo-cue": False,
                                    "speakerOn": True,
                                    "volume": 0.0,
                                    "sends": [{"isEnabled": False, "amount": -70.0}]
                                }
                            }
                        ]
                    },
                    {
                        "presetUri": None,
                        "kind": "saturator",
                        "name": "Saturator",
                        "parameters": {},
                        "deviceData": {}
                    }
                ],
                "mixer": {
                    "pan": 0.0,
                    "solo-cue": False,
                    "speakerOn": True,
                    "volume": 0.0,
                    "sends": []
                }
            }
        ]
    }
    return template

# ==========================
# 2. AUDIO SLICING
# ==========================
def slice_wav(input_wav, out_dir, num_slices=16):
    """
    Reads the input WAV file, splits it into num_slices equal parts,
    and writes them to out_dir.
    Returns a list of file paths (one per slice).
    """
    samplerate, data = wavfile.read(input_wav)
    total_samples = data.shape[0]
    slice_samples = total_samples // num_slices

    os.makedirs(out_dir, exist_ok=True)
    base = os.path.splitext(os.path.basename(input_wav))[0]
    slice_paths = []

    for i in range(num_slices):
        start = i * slice_samples
        end = total_samples if i == num_slices - 1 else (i + 1) * slice_samples
        slice_data = data[start:end]
        filename = f"{base}_slice_{i+1:02d}.wav"
        path = os.path.join(out_dir, filename)
        wavfile.write(path, samplerate, slice_data)
        print(f"Exported slice {i+1} to {path}")
        slice_paths.append(path)
    return slice_paths

# ==========================
# 3. UPDATE DRUM CELL SAMPLE URIs
# ==========================
def update_drumcell_sample_uris(data, slice_paths, current_index=0, base_uri="Samples/"):
    """
    Recursively walks the JSON data. When a dictionary with "kind" == "drumCell" is found
    and it has a key "deviceData" containing "sampleUri", replace that value with:
       base_uri + URI-encoded(basename of next slice file)
    The slices are used in document order.
    Returns the updated current_index.
    
    If there are not enough slice files, the remaining drum cells are left unchanged.
    """
    if isinstance(data, dict):
        if data.get("kind") == "drumCell" and "deviceData" in data and "sampleUri" in data["deviceData"]:
            if current_index < len(slice_paths):
                filename = os.path.basename(slice_paths[current_index])
                encoded_filename = quote(filename)
                new_uri = base_uri + encoded_filename
                data["deviceData"]["sampleUri"] = new_uri
                print(f"Updated drumCell sampleUri to {new_uri}")
                current_index += 1
        for key, value in data.items():
            current_index = update_drumcell_sample_uris(value, slice_paths, current_index, base_uri)
    elif isinstance(data, list):
        for item in data:
            current_index = update_drumcell_sample_uris(item, slice_paths, current_index, base_uri)
    return current_index

# ==========================
# 4. BUNDLE CREATION
# ==========================
def create_bundle(preset_filename, samples_folder, bundle_name):
    """
    Creates a ZIP file (bundle) named bundle_name (with extension .ablpresetbundle)
    that contains the preset file and the samples folder (with its directory structure).
    """
    with zipfile.ZipFile(bundle_name, 'w', zipfile.ZIP_DEFLATED) as zf:
        # Add the preset file at the root of the zip.
        zf.write(preset_filename, arcname=os.path.basename(preset_filename))
        print(f"Added {preset_filename} as {os.path.basename(preset_filename)}")
        # Walk through the samples folder and add its files.
        for root, dirs, files in os.walk(samples_folder):
            for file in files:
                fullpath = os.path.join(root, file)
                arcname = os.path.relpath(fullpath, os.path.dirname(samples_folder))
                zf.write(fullpath, arcname=arcname)
                print(f"Added {fullpath} as {arcname}")

# ==========================
# 5. MAIN
# ==========================
def main():
    parser = argparse.ArgumentParser(
        description="Generate a kit preset by slicing a WAV file, updating a kit template, and bundling the results into an .ablpresetbundle."
    )
    parser.add_argument("input_wav", help="Path to the input WAV file to be sliced.")
    parser.add_argument("--kit_type", default="Choke Kit", choices=["Choke Kit"],
                        help="Type of kit to generate (default: Choke Kit)")
    parser.add_argument("--preset_name", help="Name of the preset. Defaults to the input WAV file name (without extension) if not provided.")
    parser.add_argument("--num_slices", type=int, default=16, help="Number of slices to produce (default: 16)")
    parser.add_argument("--keep_files", action="store_true", 
                        help="Keep the intermediate output files (Preset.ablpreset and Samples folder) after creating the bundle.")
    args = parser.parse_args()

    # If preset_name is not provided, default it to the input WAV file's base name.
    if args.preset_name:
        preset_name = args.preset_name
    else:
        preset_name = os.path.splitext(os.path.basename(args.input_wav))[0]
        print(f"No preset name provided; defaulting to '{preset_name}'.")

    # Check if Samples folder or Preset.ablpreset file exist.
    existing_outputs = []
    if os.path.exists("Samples"):
        existing_outputs.append("Samples")
    if os.path.exists("Preset.ablpreset"):
        existing_outputs.append("Preset.ablpreset")
    if existing_outputs:
        answer = input(f"The following files/folders already exist: {', '.join(existing_outputs)}. Delete them? (y/n): ")
        if answer.lower() != "y":
            print("Exiting without deleting existing files.")
            sys.exit(1)
        for item in existing_outputs:
            if os.path.isdir(item):
                shutil.rmtree(item)
                print(f"Deleted existing folder: {item}")
            else:
                os.remove(item)
                print(f"Deleted existing file: {item}")

    # Currently only "Choke Kit" is supported.
    if args.kit_type == "Choke Kit":
        kit_template = generate_choke_kit_template(preset_name)
    else:
        print("Unsupported kit type.")
        return

    samples_folder = "Samples"         # Slices will be exported here.
    preset_output_file = "Preset.ablpreset"  # Updated preset JSON file.
    bundle_filename = f"{preset_name}.ablpresetbundle"  # Final bundle ZIP filename.

    # Slice the input WAV file.
    slice_paths = slice_wav(args.input_wav, samples_folder, num_slices=args.num_slices)

    # Update the kit template: Replace each drum cell's sampleUri with "Samples/<URI-encoded-slice-filename>".
    update_drumcell_sample_uris(kit_template, slice_paths, base_uri="Samples/")

    # Write the updated preset JSON to Preset.ablpreset.
    with open(preset_output_file, "w") as f:
        json.dump(kit_template, f, indent=2)
    print(f"Updated preset written to {preset_output_file}")

    # Create a bundle (ZIP) that contains Preset.ablpreset and the Samples folder.
    create_bundle(preset_output_file, samples_folder, bundle_filename)
    print(f"Created bundle: {bundle_filename}")

    # Optionally clean up intermediate files.
    if not args.keep_files:
        if os.path.exists("Samples"):
            shutil.rmtree("Samples")
            print("Deleted Samples folder.")
        if os.path.exists(preset_output_file):
            os.remove(preset_output_file)
            print("Deleted Preset.ablpreset file.")

if __name__ == "__main__":
    main()
```