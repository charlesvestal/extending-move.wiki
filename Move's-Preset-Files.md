An ableton move preset is the portable ablpreset format. This is a json file that includes specifications of all of the instrument presets behavior. The same format files exist for all built-in instruments, as visible in `/data/CoreLibrary/Track Presets`. These, however, have a .json extension, rather than .ablpreset. 

Track Presets (i.e. Instruments + their associated effects settings) are found in `/data/UserData/UserLibrary/Track Presets` and are accessible via the move manager at http://move.local/files/Track%20Presets. Audio Effects can be found in `/data/UserData/UserLibrary/Audio Effects` and similarly can be accessed at httpL//move.local/files/Audio%20Effects, despite not being linked from the main Move Manager UI.  

An example .ablpreset file is below:

```{
  "$schema": "http://tech.ableton.com/schema/song/1.4.4/devicePreset.json",
  "kind": "instrumentRack",
  "name": "Move & Note Drift Template",
  "parameters": {
    "Enabled": true,
    "Macro0": {
      "value": 0.0,
      "customName": "Nothing needs to be mapped"
    },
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
      "color": 14,
      "devices": [
        {
          "presetUri": null,
          "kind": "instrumentRack",
          "name": "Drift",
          "parameters": {
            "Enabled": true,
            "Macro0": {
              "value": 64.72940826416016,
              "customName": "Filter"
            },
            "Macro1": {
              "value": 0.0,
              "customName": "Resonance"
            },
            "Macro2": {
              "value": 127.0,
              "customName": "LFO Amount"
            },
            "Macro3": {
              "value": 7.289646625518799,
              "customName": "LFO Speed"
            },
            "Macro4": {
              "value": 0.0,
              "customName": "Attack"
            },
            "Macro5": {
              "value": 59.442405700683594,
              "customName": "Decay"
            },
            "Macro6": {
              "value": 0.0,
              "customName": "Sustain"
            },
            "Macro7": {
              "value": 79.62698364257813,
              "customName": "Release"
            }
          },
          "chains": [
            {
              "name": "",
              "color": 14,
              "devices": [
                {
                  "presetUri": null,
                  "kind": "drift",
                  "name": "Zonk Pluck",
                  "parameters": {
                    "CyclingEnvelope_Hold": 0.0,
                    "CyclingEnvelope_MidPoint": 0.5,
                    "CyclingEnvelope_Mode": "Freq",
                    "CyclingEnvelope_Rate": 4.999998569488525,
                    "CyclingEnvelope_Ratio": 1.0,
                    "CyclingEnvelope_SyncedRate": 15,
                    "CyclingEnvelope_Time": 1.0000001192092896,
                    "Enabled": true,
                    "Envelope1_Attack": {
                      "value": 0.0,
                      "macroMapping": {
                        "macroIndex": 4,
                        "rangeMin": 0.0,
                        "rangeMax": 60.0
                      }
                    },
                    "Envelope1_Decay": {
                      "value": 1.352653980255127,
                      "macroMapping": {
                        "macroIndex": 5,
                        "rangeMin": 0.004999999888241291,
                        "rangeMax": 60.0
                      }
                    },
                    "Envelope1_Release": {
                      "value": 5.822481632232666,
                      "macroMapping": {
                        "macroIndex": 7,
                        "rangeMin": 0.009999999776482582,
                        "rangeMax": 60.0
                      }
                    },
                    "Envelope1_Sustain": {
                      "value": 0.0,
                      "macroMapping": {
                        "macroIndex": 6,
                        "rangeMin": 0.0,
                        "rangeMax": 1.0
                      }
                    },
                    "Envelope2_Attack": 0.0,
                    "Envelope2_Decay": 0.004999999888241291,
                    "Envelope2_Release": 9.425044059753418,
                    "Envelope2_Sustain": 0.0,
                    "Filter_Frequency": {
                      "value": 676.1937255859375,
                      "macroMapping": {
                        "macroIndex": 0,
                        "rangeMin": 20.0,
                        "rangeMax": 19999.99609375
                      }
                    },
                    "Filter_HiPassFrequency": 10.0,
                    "Filter_ModAmount1": 0.0,
                    "Filter_ModAmount2": 0.8522539734840393,
                    "Filter_ModSource1": "Env 2 / Cyc",
                    "Filter_ModSource2": "Env 1",
                    "Filter_NoiseThrough": false,
                    "Filter_OscillatorThrough1": true,
                    "Filter_OscillatorThrough2": false,
                    "Filter_Resonance": {
                      "value": 0.0,
                      "macroMapping": {
                        "macroIndex": 1,
                        "rangeMin": 0.0,
                        "rangeMax": 1.0099999904632568
                      }
                    },
                    "Filter_Tracking": 0.0,
                    "Filter_Type": "II",
                    "Global_DriftDepth": 0.5234375,
                    "Global_Envelope2Mode": "Env",
                    "Global_Glide": 0.0,
                    "Global_Legato": false,
                    "Global_MonoVoiceDepth": 1.0,
                    "Global_NotePitchBend": true,
                    "Global_PitchBendRange": 2,
                    "Global_PolyVoiceDepth": 1.0,
                    "Global_ResetOscillatorPhase": true,
                    "Global_SerialNumber": 0,
                    "Global_StereoVoiceDepth": 1.0,
                    "Global_Transpose": 0,
                    "Global_UnisonVoiceDepth": 1.0,
                    "Global_VoiceCount": "8",
                    "Global_VoiceMode": "Stereo",
                    "Global_VolVelMod": 0.10000000149011612,
                    "Global_Volume": 0.5,
                    "Lfo_Amount": {
                      "value": 1.0,
                      "macroMapping": {
                        "macroIndex": 2,
                        "rangeMin": 0.0,
                        "rangeMax": 1.0
                      }
                    },
                    "Lfo_ModAmount": 0.0,
                    "Lfo_ModSource": "Env 2 / Cyc",
                    "Lfo_Mode": "Freq",
                    "Lfo_Rate": {
                      "value": 0.19999998807907104,
                      "macroMapping": {
                        "macroIndex": 3,
                        "rangeMin": 0.17000000178813934,
                        "rangeMax": 1700.0
                      }
                    },
                    "Lfo_Ratio": 1.0,
                    "Lfo_Retrigger": false,
                    "Lfo_Shape": "Sine",
                    "Lfo_SyncedRate": 15,
                    "Lfo_Time": 1.0000001192092896,
                    "Mixer_NoiseLevel": 0.0,
                    "Mixer_NoiseOn": false,
                    "Mixer_OscillatorGain1": 0.9761903882026672,
                    "Mixer_OscillatorGain2": 0.5000000596046448,
                    "Mixer_OscillatorOn1": true,
                    "Mixer_OscillatorOn2": false,
                    "ModulationMatrix_Amount1": 0.0,
                    "ModulationMatrix_Amount2": 0.0,
                    "ModulationMatrix_Amount3": 0.0,
                    "ModulationMatrix_Source1": "Env 1",
                    "ModulationMatrix_Source2": "Env 2 / Cyc",
                    "ModulationMatrix_Source3": "LFO",
                    "ModulationMatrix_Target1": "None",
                    "ModulationMatrix_Target2": "None",
                    "ModulationMatrix_Target3": "None",
                    "Oscillator1_Shape": 0.0,
                    "Oscillator1_ShapeMod": 0.0,
                    "Oscillator1_ShapeModSource": "LFO",
                    "Oscillator1_Transpose": 0,
                    "Oscillator1_Type": "Sine",
                    "Oscillator2_Detune": 0.0,
                    "Oscillator2_Transpose": -1,
                    "Oscillator2_Type": "Sine",
                    "PitchModulation_Amount1": 1.0,
                    "PitchModulation_Amount2": 0.0,
                    "PitchModulation_Source1": "Env 2 / Cyc",
                    "PitchModulation_Source2": "LFO"
                  },
                  "deviceData": {}
                }
              ],
              "mixer": {
                "pan": 0.0,
                "solo-cue": false,
                "speakerOn": true,
                "volume": 0.0,
                "sends": []
              }
            }
          ]
        },
        {
          "presetUri": null,
          "kind": "reverb",
          "name": "Swap for other Move/Note-compatible FX",
          "parameters": {
            "AllPassGain": 0.6000000238418579,
            "AllPassSize": 0.4000000059604645,
            "BandFreq": 829.999755859375,
            "BandHighOn": false,
            "BandLowOn": true,
            "BandWidth": 5.849999904632568,
            "ChorusOn": true,
            "CutOn": true,
            "DecayTime": 1200.0001220703125,
            "DiffuseDelay": 0.5,
            "EarlyReflectModDepth": 17.5,
            "EarlyReflectModFreq": 0.29770001769065857,
            "Enabled": true,
            "FlatOn": true,
            "FreezeOn": false,
            "HighFilterType": "Shelf",
            "MixDiffuse": 1.0,
            "MixDirect": 0.0,
            "MixReflect": 1.0,
            "PreDelay": 2.5,
            "RoomSize": 99.99999237060548,
            "RoomType": "SuperEco",
            "ShelfHiFreq": 4500.00146484375,
            "ShelfHiGain": 0.699999988079071,
            "ShelfHighOn": true,
            "ShelfLoFreq": 90.0,
            "ShelfLoGain": 1.0,
            "ShelfLowOn": true,
            "SizeModDepth": 0.019999999552965164,
            "SizeModFreq": 0.020000001415610313,
            "SizeSmoothing": "Fast",
            "SpinOn": true,
            "StereoSeparation": 100.0
          },
          "deviceData": {}
        },
        {
          "presetUri": null,
          "kind": "delay",
          "name": "Swap for other Move/Note-compatible FX",
          "parameters": {
            "DelayLine_CompatibilityMode": "D",
            "DelayLine_Link": true,
            "DelayLine_OffsetL": 0.0,
            "DelayLine_OffsetR": 0.0,
            "DelayLine_PingPong": false,
            "DelayLine_PingPongDelayTimeL": 1.0,
            "DelayLine_PingPongDelayTimeR": 1.0,
            "DelayLine_SimpleDelayTimeL": 100.0,
            "DelayLine_SimpleDelayTimeR": 100.0,
            "DelayLine_SmoothingMode": "Repitch",
            "DelayLine_SyncL": true,
            "DelayLine_SyncR": true,
            "DelayLine_SyncedSixteenthL": "3",
            "DelayLine_SyncedSixteenthR": "4",
            "DelayLine_TimeL": 0.3749999403953552,
            "DelayLine_TimeR": 0.3749999403953552,
            "DryWet": 0.0,
            "DryWetMode": "Equal-loudness",
            "EcoProcessing": true,
            "Enabled": true,
            "Feedback": 0.5,
            "Filter_Bandwidth": 8.0,
            "Filter_Frequency": 999.9998779296876,
            "Filter_On": true,
            "Freeze": false,
            "Modulation_AmountFilter": 0.0,
            "Modulation_AmountTime": 0.0,
            "Modulation_Frequency": 0.5
          },
          "deviceData": {}
        }
      ],
      "mixer": {
        "pan": 0.0,
        "solo-cue": false,
        "speakerOn": true,
        "volume": 0.0,
        "sends": []
      }
    }
  ]
}
```

When uploading a preset, it is delivered in a .ablpresetbundle file. This is just a .zip file with a different extension, that contains a  .ablpreset file and any associated samples (for a Drum Kit preset).

![CleanShot 2025-01-29 at 17 21 04@2x](https://github.com/user-attachments/assets/591868d9-4ca9-4367-bfe3-e98a8fcff91c)

# Existing Presets

You can, of course, edit any existing .json or .ablpreset file (including modifying Wavetable presets). Note that Move does not support all features of Wavetable, so you may end up with an unplayable patch!
