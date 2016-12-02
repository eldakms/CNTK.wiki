The CNTKBinaryReader (later simply *binary reader*) is designed to be used on large data corpuses formatted according to the specification below. It supports the following main features:
* Multiple input streams (inputs) per file
* Both sparse and dense inputs
* Variable length sparse sequences

The Scripts/ctf2bin.py script can be used to convert data in the CNTKTextFormat into the CNTKBinaryFormat. Alternatively, one can implement the schema defined below.

# Input Schema

The binary format is composed of 3 major sections:

1. header
2. offsets table
3. data

Each section is concatenated together into one contiguous file.

## Header

The header contains information regarding the data in the file. It enables the binary file to be used with minimal information provided in the config. Below is the format of the header.

| count | type | name |
|-------|------|------|
| 1     | int64_t | version number |
| 1     | int64_t | number of chunks |
| 1     | int32_t | number of inputs |
| numInputs | matHeader | input header |

version number is the version of the binary format that the file was created for. The current version number is 1.

number of chunks corresponds to the number of chunks (defined below) in the file.

number of inputs corresponds to the number of input streams in the file.

### matHeader

matHeader is a compound type describing the required information for each input stream. It is defined as:

| count | type | name |
|-------|------|------|
| 1     | int32_t | len |
| len   | char | name |
| 1     | int32_t | deserializer |
| 1     | deserializer | deserializer header data |

len is the number of characters in the name variable.

name is the name of the stream. It is the same name that one will use as the name of the input node in the BrainScript specification.

deserializer is the deserializer that should be used to deserialize the binary data stored on disk. Currently there are two deserializers:
* DenseBinaryDataDeserializer
* SparseBinaryDataDeserializer

Each deserializer requires certain input parameters. These parameters are packed immediately after the deserializer type. Below are the specifications for the header data for the deserializers defined above.

#### DenseBinaryDataDeserializer:

| count | type | name |
|-------|------|------|
| 1     | int32_t | elemType |
| 1     | int32_t | sampleSize |

elemType is 0 if the values are floats, and 1 if the values are dobules.

sampleSize is the size (i.e., number of columns) in one input sample.

#### SparseBinaryDataDeserializer:

| count | type | name |
|-------|------|------|
| 1     | int32_t | storageType |
| 1     | int32_t | elemType |
| 1     | int32_t | isSequence |
| 1     | int32_t | sampleSize |

storageType is the storage type of the matrix. Currently only sparse CSC (with value 0) is supported.

elemType is 0 if the values are floats, and 1 if the values are dobules.

isSequence is 0 if the input is not a sequence, and 1 if the input is a sequence.

sampleSize is the size (i.e., number of columns) in one input sample.


## Offsets Table

In the binary format, the data section is broken into chunks. The chunks should be sized such that reading one chunk can be done efficiently on the underlying platform. Since the chunks can be variable sized, an offsets table is required to indicate the starting position of each chunk in the data section. The offsets table also contains the number of sequences, and the number of samples in the chunk for efficient retrieval. Below is the specification for the offsets table:

| count | type | name |
|-------|------|------|
| numChunks | offsets table row | offsets row |

numChunks is the number of chunks defined in the header. offsets table row is a compound type defined as:

| count | type | name |
|-------|------|------|
| 1     | int64_t | offset | 
| 1     | int32_t | numSequences | 
| 1     | int32_t | numSamples |

offset is the number of bytes from the start of the data portion that the chunk begins.

numSequences is the number of sequences in the chunk.

numSamples is the number of samples in the chunk. This is defined as the sum of the number of samples in each sequence. The number of samples in a sequence is defined as the maximum number of samples over all inputs for that sequence.

## Data

The data portion contains the data outlined in chunks as described above. It is constructed by serializing all of the sequences for each input, in the order the inputs were defined in the header. Note that this means that the input formats can be serialized in an arbitrary order, depending on preference.

| count | type | name |
|-------|------|------|
| numInputs | serialized input | data |

### Serialized Input

Input is serialized such that the deserializer can read the data from the chunk. Below are the serialization specifications for the deserialer defined in the [matHeader](#matHeader) section.