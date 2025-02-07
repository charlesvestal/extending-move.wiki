`TODO: make these into .ablpresetbundle files so you don't have to use scp/sftp`

While you cannot create Melodic Sampler presets from Live, you can generate preset files and add the samples and preset files to the device.

Below is a script to generate presets based on a folder of wav files. 

To use it, edit the base URI for where your samples will be located on the Move. You will end up with a number of .ablpreset files, and your samples moved to `./Samples`

Upload (via ssh/sftp) your presets via and the `Samples` folder to `/data/UserData/TrackPresets` and the samples to `/data/UserLibrary/Samples` 

Restarting or will let you choose the Melodic Sampler presets, preconfigured with the appropriate sample.

```import os
import json
import urllib.parse
from pathlib import Path
import copy
import shutil  # Import added to handle file moving

# === Configuration ===

# Base URI path for Ableton (Using relative path "Samples/")
ABLETON_BASE_URI = "Samples/"

# Directory to save generated presets (root directory)
PRESETS_DIRECTORY = "."  # Represents the current (root) directory

# Directory to store samples
SAMPLES_DIRECTORY = "Samples"

# JSON Template for Ableton Preset
PRESET_TEMPLATE = {
    "$schema": "http://tech.ableton.com/schema/song/1.4.5/devicePreset.json",
    "kind": "instrumentRack",
    "name": "Sampler",
    "lockId": 1001,
    "lockSeal": 1472017714,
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
                    "kind": "melodicSampler",
                    "name": "",
                    "parameters": {
                        "Enabled": True,
                        "Voice_AmplitudeEnvelope_Attack": 0.0001,
                        "Voice_AmplitudeEnvelope_Decay": 60.0,
                        "Voice_AmplitudeEnvelope_Release": 0.021561026573181152,
                        "Voice_AmplitudeEnvelope_Sustain": 0.25,
                        "Voice_AmplitudeEnvelope_SustainMode": "Gate",
                        "Voice_Detune": 0.0,
                        "Voice_FilterEnvelope_Attack": 0.0001,
                        "Voice_FilterEnvelope_Decay": 0.6,
                        "Voice_FilterEnvelope_On": False,
                        "Voice_FilterEnvelope_Release": 0.05,
                        "Voice_FilterEnvelope_Sustain": 0.0,
                        "Voice_Filter_Frequency": 22000.0,
                        "Voice_Filter_FrequencyModulationAmounts_EnvelopeAmount": 0,
                        "Voice_Filter_FrequencyModulationAmounts_LfoAmount": 0.0,
                        "Voice_Filter_On": True,
                        "Voice_Filter_Resonance": 0.0,
                        "Voice_Filter_Slope": "12",
                        "Voice_Filter_Type": "Lowpass",
                        "Voice_Gain": 1.0,
                        "Voice_Lfo_On": True,
                        "Voice_Lfo_Rate": 1.0,
                        "Voice_Lfo_Type": "Sine",
                        "Voice_PlaybackLength": 1.0,
                        "Voice_PlaybackStart": 0.0,
                        "Voice_Transpose": 0,
                        "Voice_VelocityToVolume": 0.5,
                        "Volume": -12.0
                    },
                    "deviceData": {
                        "sampleUri": ""  # To be filled
                    }
                },
                {
                    "presetUri": None,
                    "kind": "delay",
                    "name": "Delay",
                    "parameters": {
                        "DelayLine_CompatibilityMode": "D",
                        "DelayLine_Link": True,
                        "DelayLine_OffsetL": 0.00208106637,
                        "DelayLine_OffsetR": 0.00208106637,
                        "DelayLine_PingPong": False,
                        "DelayLine_PingPongDelayTimeL": 1.0,
                        "DelayLine_PingPongDelayTimeR": 1.0,
                        "DelayLine_SimpleDelayTimeL": 100.0,
                        "DelayLine_SimpleDelayTimeR": 100.0,
                        "DelayLine_SmoothingMode": "Repitch",
                        "DelayLine_SyncL": True,
                        "DelayLine_SyncR": True,
                        "DelayLine_SyncedSixteenthL": "3",
                        "DelayLine_SyncedSixteenthR": "3",
                        "DelayLine_TimeL": 0.00598167488,
                        "DelayLine_TimeR": 0.00544072734,
                        "DryWet": 0.0,
                        "DryWetMode": "Linear",
                        "EcoProcessing": True,
                        "Enabled": True,
                        "Feedback": 0.57598424,
                        "Filter_Bandwidth": 9.0,
                        "Filter_Frequency": 1002.16113281,
                        "Filter_On": True,
                        "Freeze": False,
                        "Modulation_AmountFilter": 0.0,
                        "Modulation_AmountTime": 0.0,
                        "Modulation_Frequency": 2.0
                    },
                    "deviceData": {}
                },
                {
                    "presetUri": None,
                    "kind": "reverb",
                    "name": "",
                    "parameters": {
                        "AllPassGain": 0.78494441509,
                        "AllPassSize": 1.0,
                        "BandFreq": 844.89019775,
                        "BandHighOn": True,
                        "BandLowOn": True,
                        "BandWidth": 7.22916650772,
                        "ChorusOn": False,
                        "CutOn": False,
                        "DecayTime": 12458.91503906,
                        "DiffuseDelay": 0.5,
                        "EarlyReflectModDepth": 2.0,
                        "EarlyReflectModFreq": 0.16887205839,
                        "Enabled": True,
                        "FlatOn": False,
                        "FreezeOn": False,
                        "HighFilterType": "Shelf",
                        "MixDiffuse": 1.29893386364,
                        "MixDirect": 0.0,
                        "MixReflect": 1.17513549328,
                        "PreDelay": 23.87024116516,
                        "RoomSize": 442.76449584961,
                        "RoomType": "SuperEco",
                        "ShelfHiFreq": 4500.00146484,
                        "ShelfHiGain": 1.0,
                        "ShelfHighOn": True,
                        "ShelfLoFreq": 90.0000076294,
                        "ShelfLoGain": 1.0,
                        "ShelfLowOn": True,
                        "SizeModDepth": 0.01999999955,
                        "SizeModFreq": 0.01999999955,
                        "SizeSmoothing": "Fast",
                        "SpinOn": False,
                        "StereoSeparation": 120.0
                    },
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

def url_encode_path(path):
    """
    URL-encode the given file path for use in sampleUri.
    """
    return urllib.parse.quote(path)

def generate_preset(wav_filename, preset_path, sample_uri):
    """
    Generate and save the preset .ablpreset file.
    """
    # Deep copy the template to avoid modifying the original
    preset = copy.deepcopy(PRESET_TEMPLATE)
    
    # Update the sampleUri in the preset
    preset["chains"][0]["devices"][0]["deviceData"]["sampleUri"] = sample_uri
    
    # Optionally, you can customize other parts of the preset here
    
    # Write the preset to the .ablpreset file
    with open(preset_path, 'w', encoding='utf-8') as f:
        json.dump(preset, f, indent=2)
    print(f"Preset created: {preset_path}")

def main():
    # Get current working directory
    current_dir = os.getcwd()
    
    # Paths for Presets and Samples directories
    presets_dir = os.path.join(current_dir, PRESETS_DIRECTORY)
    samples_dir = os.path.join(current_dir, SAMPLES_DIRECTORY)
    
    # Create Samples directory if it doesn't exist
    Path(samples_dir).mkdir(parents=True, exist_ok=True)
    print(f"Samples will be moved to: {samples_dir}")
    
    # Iterate over all files in current directory
    for file in os.listdir(current_dir):
        if file.lower().endswith('.wav'):
            wav_full_path = os.path.join(current_dir, file)
            new_wav_path = os.path.join(samples_dir, file)
            
            # Move the .wav file to the Samples directory
            try:
                shutil.move(wav_full_path, new_wav_path)
                print(f"Moved '{file}' to '{samples_dir}'")
            except Exception as e:
                print(f"Failed to move '{file}': {e}")
                continue  # Skip to the next file if moving fails
            
            # Encode the relative path for sampleUri
            # Since ABLETON_BASE_URI is "Samples/", the relative path is "Samples/filename.wav"
            relative_path_uri = f"{ABLETON_BASE_URI}{file}"
            encoded_path = url_encode_path(relative_path_uri)
            sample_uri = f"{encoded_path}"
            
            # Define preset filename with .ablpreset extension
            preset_filename = os.path.splitext(file)[0] + ".ablpreset"
            preset_full_path = os.path.join(presets_dir, preset_filename)
            
            # Generate the preset
            generate_preset(file, preset_full_path, sample_uri)
    
    print("All presets have been generated and saved to the root directory.")

if __name__ == "__main__":
    main()```
