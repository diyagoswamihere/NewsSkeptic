# **Smart News Skeptic AI - Advanced Crisis Detection System**



***Overview***

My intelligent news analysis tool that automatically detects concerning content, identifies bias, and provides comprehensive verification guidance for news articles. Built specifically to handle serious news events like violence, disasters, and public safety threats with appropriate urgency classification.



***Key Features***

1. Advanced Crisis Detection



Smart Severity Scoring: 0-20 scale with weighted categories

Context-Aware Analysis: Understands when "shooting" at a "school" requires urgent attention

Real-Time Classification: Immediate identification of critical vs routine news



2\. Comprehensive Content Analysis



Bias Detection: Identifies manipulation techniques and loaded language

Source Credibility: Evaluates anonymous sources and weasel words

Emotional Analysis: Detects sensationalism and fear-mongering tactics



3\. Intelligent Verification System



Priority-Based Tasks: Critical claims ranked by importance

Fact-Check Guidance: Specific questions tailored to content type

Authority Source Tracking: Highlights official vs unofficial information



***Installation***

1. Prerequisites

Python 3.7 or higher



2\. Setup Instructions



a) Clone or download the project files

b) Install required dependencies:

!pip install -r requirements.txt

c) Download NLTK data:

import nltk

nltk.download('punkt')


3\. Basic Usage

python newsskeptic.py



***Analysis Categories***



1. Severity Levels



CRITICAL - IMMEDIATE ATTENTION REQUIRED (15+ points)

HIGH CONCERN - VERIFY IMMEDIATELY (8-14 points)

MODERATE CONCERN - NEEDS VERIFICATION (4-7 points)

LOW CONCERN - STANDARD FACT-CHECK (1-3 points)

MINIMAL CONCERN - ROUTINE MONITORING (<1 point)



2\. Crisis Categories Detected



Extreme Violence: Shootings, attacks, murders (Weight: 5.0x)

Disasters: Natural disasters, building collapses (Weight: 4.0x)

Health Emergencies: Outbreaks, contamination (Weight: 3.5x)

Criminal Activity: Arrests, investigations (Weight: 2.5x)



***Technical Architecture***



1. Core Components



SmartNewsAnalyzer: Main analysis engine

Crisis Detection: Weighted keyword matching with context amplification

Content Extraction: Multi-strategy web scraping with fallbacks

Language Analysis: Bias detection and emotional manipulation scoring

Report Generation: Comprehensive markdown output with actionable insights



2\. Advanced Features



Context Amplification: "School shooting" scores higher than "basketball shooting"

Frequency Impact: Multiple crisis mentions increase severity appropriately

Authority Source Recognition: Prioritizes police/official statements

Domain Reputation: Flags questionable news sources



***Performance Optimizations***



Intelligent Content Extraction: BBC-specific selectors and universal fallbacks

Duplicate Prevention: Removes repeated content for cleaner analysis

Timeout Handling: 15-second request timeout prevents hanging

Error Recovery: Graceful fallback strategies for content extraction



***Output Files***

**Analysis Report Structure**



1.Severity Assessment: Crisis level and numerical score

2.Critical Claims: High-priority statements requiring verification

3.Language Analysis: Bias indicators and manipulation techniques

4.Verification Priorities: Specific fact-checking tasks ranked by urgency

5.Recommendations: Action items based on severity classification



***Innovation Highlights***



1.Context-Aware Scoring: First system to properly weight "school shooting" vs "sports shooting"

2.Multi-Layer Bias Detection: Anonymous sources + loaded language + emotional triggers

3.Priority-Based Verification: Critical claims automatically ranked by importance

4.Real-Time Crisis Classification: Immediate identification of breaking serious news



***Technical Differentiators***



1.Advanced Web Scraping: Handles diverse site structures with smart fallbacks

2.Emotional Manipulation Detection: Identifies fear-mongering and sensationalism

3.Authority Source Recognition: Distinguishes official vs unofficial information

4.Comprehensive Scoring System: 0-20 scale with weighted categories



#### **Author:** Diya Goswami



