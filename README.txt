OMAZU Cruise on-device model - kanana1.5-2.1b-r159-q4_0.gguf

File
  kanana1.5-2.1b-r159-q4_0.gguf
  Size:    1,241,435,168 bytes
  SHA-256: d5522bb25bb8f97fc272087e8197e464cc291f3a1e9a5e90b5e34c57245431d4

Original work
  Kanana 1.5 2.1B Instruct by Kakao Corp.
  Hugging Face: kakaocorp/kanana-1.5-2.1b-instruct-2505
  Revision: 7df4bc35ccd610e451809d7106e1c3cf82bfd44c
  License: Apache License 2.0 (full text in LICENSE)

Changes (this file is a modified work, not the original)
  1. The OMAZU project fine-tuned the original model with LoRA on OMAZU cruise question data
     and merged the LoRA weights into the model (2026-12-03).
  2. The merged model was converted to GGUF and quantized to Q4_0 with llama.cpp commit cd959ba.

Notes
  - This file is distributed under the Apache License 2.0. See LICENSE.
  - No NOTICE file from the original was recorded; none is reproduced here.
  - This is not an official Kakao release. Kakao Corp. does not endorse or warrant this file,
    and no Kakao trademark is licensed by this distribution.
  - Provided "AS IS", without warranties or conditions of any kind.
  - This repository holds only the model release files; it contains no app source code.

Changes to the file are published under a new release tag; an uploaded file is never replaced under the same tag.
