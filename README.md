# Audio Diarizer Model

A web-based audio diarization application that identifies and separates different speakers in audio recordings. This tool processes audio files and provides speaker segmentation with timestamps, helping users understand "who spoke when" in multi-speaker conversations.

## Overview
Audio diarization is the process of partitioning an audio stream into homogeneous segments according to the speaker identity. This application provides an intuitive web interface for uploading audio files and obtaining detailed speaker diarization results.

## Features
- Web-based Interface: User-friendly web application built with Flask
- Audio Upload: Support for various audio file formats
- Speaker Identification: Automatic detection and labeling of different speakers
- Timestamp Generation: Precise time markers for speaker segments
- Real-time Processing: Efficient audio processing pipeline
- Results Visualization: Clear presentation of diarization results

## Technology Stack
Backend: Python, Flask
Audio Processing: PyAnnote.audio / similar diarization libraries
Frontend: HTML, CSS
File Handling: Local storage system for uploads

## Supported Audio Formats
- WAV
- MP3
- M4A
- FLAC
- OGG

## Limitations
- Speaker identification based on acoustic features only
- May require fine-tuning for specific use cases
- Performance varies with audio quality and number of speakers
