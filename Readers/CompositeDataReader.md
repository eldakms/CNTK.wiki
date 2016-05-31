# Composition of Deserializers and Transformations
The composite data reader enables to compose data deserializers and transformation of supporting reader modules
(currently: [CNTK Text Format Reader](./CNTKTextFormat-Reader), [[Image reader]], and [[ExperimentalHTKMLF
Reader]]).
It is implicitly being used when the reader configuration section includes the ```deserializers``` key to
describe the composition of several data deserializers.

The composite data readers acts as a factory for the new readers.
Its main responsibility is to read the configuration and create the corresponding set of deserializers, the
corpus descriptor, transformers, randomizer and packer, providing the following functionality:
* all input sequences are defined by the corpus descriptor,
* deserializers provide sequences according to the corpus descriptor,
* sequences can be transformed by the transformers applied on top of data deserializer,
* deserializers are bound together using the bundler - it bundles sequences with the same sequence id retrieved from different deserializers, and
* packer is used to pack randomized sequences into the minibatch.
The composite reader is currently also responsible for asynchronous prefetching of the minibatch data.

## Configuration format

The snippet below describes a reader configuration section with data deserializer composition:

    reader = [
        verbosity=0
        randomize=true
        randomizationWindow=3600
        useLegacy=false

        deserializers=[
            <deserializerConfiguration1>:
            <deserializerConfiguration2>:
            ...
        ]
    ]

Each data deserializer configuration is specified as:

    [   
        type="DeserializerName"
        module="ReaderModuleName"

        # Plus more data deserializer-specific options

        # Input streams
        input=[
            InputName1=[<inputConfiguration>]:
            InputName2=[<inputConfiguration>]:
            ...
        ]
    ]

An input configuration contains input-specific options and, optionally, transformations:

    [
        # Per-input data deserializer-specific options

        # Optionally a pipeline of transformations, to be implemented by data deserializer's reader module:
        transforms=[
           <transformationConfiguration1>:
           <transformationConfiguration2>:
           ...
        ]
    ]

Finally, transformation configuration identify the transformation type plus any transformation-specific
options:

    [
        type="Crop"
        # Plus transformation-specific options
    ]

## Configuration options
TODO

    bool frameMode = config(L"frameMode", false);
    bool truncated = config(L"truncated", false);
        m_truncationLength = config(L"truncationLength", 0);

    m_precision = config("precision", "float");

        bool cleanse = config(L"checkData", true);
    int verbosity = config(L"verbosity", 0);
    bool randomize = config(L"randomize", false);

    bool multiThreadedDeserialization = config(L"multiThreadedDeserialization", false);
        size_t randomizationWindow = config(L"randomizationWindow", requestDataSize);
        bool useLegacyRandomization = config(L"useLegacyRandomization", false);
        readerConfig(L"deserializers", ConfigParameters::Array(argvector<ConfigValue>(vector<ConfigValue> {})));
    std::string deserializerModule = deserializerConfig("module");
    std::wstring deserializerType = deserializerConfig("type");

    std::string defaultModule = deserializerConfig("module");
    argvector<ConfigParameters> inputs = deserializerConfig("input");
auto inputSections = TryGetSectionsWithParameter(inputs[i], "transforms");

# Reader modules exposing data deserializer and transformer interfaces

# Examples

* These end-to-end tests:
* https://github.com/Microsoft/CNTK/tree/master/Tests/EndToEndTests/Speech/ExperimentalHtkmlfReader/LSTM/FullUtterance
* https://github.com/Microsoft/CNTK/tree/master/Tests/EndToEndTests/Image/AlexNet
* And these unit tests:
* https://github.com/Microsoft/CNTK/blob/master/Tests/UnitTests/ReaderTests/Config/ImageAndTextReaderSimple_Config.cntk
* https://github.com/Microsoft/CNTK/blob/master/Tests/UnitTests/ReaderTests/Config/CNTKTextFormatReader/dense.cntk

# TODOs
* Corpus
* Corpus comment in example
* Describe which deserializers are exposed through which module.
* Rename this to data deserializer composition and transforms
* Corpus descriptor not fully implemented yet.
