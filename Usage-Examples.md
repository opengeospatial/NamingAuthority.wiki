# Introduction

This page provides informative examples of how OGC names can be used in metadata, data and other resources.

# ISO 19139 Metadata

Below is an example of how the persistent URI of SOS 2.0 (http://www.opengis.net/doc/IS/SOS/2.0) could be used within ISO 19139 metadata. The structure of the persistent URIs is presented in OGC 09-047r3 on the [OGC-NA policies web page](http://www.opengeospatial.org/standards/na). Note as well that this example includes two reports, one for compliance to the SOS 2.0 standard and another for compliance to SOS Observation Retrieval by ID conformance class (http://www.opengis.net/spec/SOS/2.0/conf/obsByIdRetrieval). The same approach could be applied to individual requirements in a conformance class as well.

```xml
    <gmd:dataQualityInfo>
        <gmd:DQ_DataQuality>
            <gmd:scope>
                <gmd:DQ_Scope>
                    <gmd:level>
                        <gmd:MD_ScopeCode codeList="http://www.isotc211.org/2005/resources/codeList.xml#MD_ScopeCode" codeListValue="service">service</gmd:MD_ScopeCode>
                    </gmd:level>
                </gmd:DQ_Scope>
            </gmd:scope>
            <gmd:report>
                <gmd:DQ_DomainConsistency>
                    <gmd:nameOfMeasure>
                        <gco:CharacterString>Sensor Observation Service (SOS) 2.0 Compliance</gco:CharacterString>
                    </gmd:nameOfMeasure>
                    <gmd:result>
                        <gmd:DQ_ConformanceResult>
                            <gmd:specification>
                                <gmd:CI_Citation>
                                    <gmd:title>
                                        <gco:CharacterString>Sensor Observation Service (SOS) 2.0</gco:CharacterString>
                                    </gmd:title>
                                    <gmd:date>
                                        <gmd:CI_Date>
                                            <date>
                                                <gco:Date>2012-04-20</gco:Date>
                                            </date>
                                            <dateType>
                                                <gmd:CI_DateTypeCode codeList="http://www.isotc211.org/2005/resources/codeList.xml#CI_DateTypeCode" codeListValue="publication"/>
                                            </dateType>
                                        </gmd:CI_Date>
                                    </gmd:date>
                                    <gmd:identifier>
                                        <gmd:MD_Identifier>
                                            <gmd:code>
                                                <gco:CharacterString>http://www.opengis.net/doc/IS/SOS/2.0</gco:CharacterString>
                                            </gmd:code>
                                        </gmd:MD_Identifier>
                                    </gmd:identifier>                                    
                                </gmd:CI_Citation>
                            </gmd:specification>
                            <gmd:explanation>
                                <gco:CharacterString>This service satisfies all of the requirements of the SOS 2.0 standard</gco:CharacterString>
                            </gmd:explanation>
                            <gmd:pass>
                                <gco:Boolean>true</gco:Boolean>
                            </gmd:pass>
                        </gmd:DQ_ConformanceResult>
                    </gmd:result>
                </gmd:DQ_DomainConsistency>
            </gmd:report> 
            <gmd:report>
                <gmd:DQ_DomainConsistency>
                    <gmd:nameOfMeasure>
                        <gco:CharacterString>Compliance to SOS Observation Retrieval by ID Conformance Class</gco:CharacterString>
                    </gmd:nameOfMeasure>
                    <gmd:result>
                        <gmd:DQ_ConformanceResult>
                            <gmd:specification>
                                <gmd:CI_Citation>
                                    <gmd:title>
                                        <gco:CharacterString>Sensor Observation Service (SOS) 2.0 - SOS Observation Retrieval by ID - Conformance Class</gco:CharacterString>
                                    </gmd:title>
                                    <gmd:date>
                                        <gmd:CI_Date>
                                            <date>
                                                <gco:Date>2012-04-20</gco:Date>
                                            </date>
                                            <dateType>
                                                <gmd:CI_DateTypeCode codeList="http://www.isotc211.org/2005/resources/codeList.xml#CI_DateTypeCode" codeListValue="publication"/>
                                            </dateType>
                                        </gmd:CI_Date>
                                    </gmd:date>
                                    <gmd:identifier>
                                        <gmd:MD_Identifier>
                                            <gmd:code>
                                                <gco:CharacterString>http://www.opengis.net/spec/SOS/2.0/conf/obsByIdRetrieval</gco:CharacterString>
                                            </gmd:code>
                                        </gmd:MD_Identifier>
                                    </gmd:identifier>                                    
                                </gmd:CI_Citation>
                            </gmd:specification>
                            <gmd:explanation>
                                <gco:CharacterString>This service accepts GetObservationById requests as defined in Subclause 9.2.1.1 of the SOS 2.0 standard</gco:CharacterString>
                            </gmd:explanation>
                            <gmd:pass>
                                <gco:Boolean>true</gco:Boolean>
                            </gmd:pass>
                        </gmd:DQ_ConformanceResult>
                    </gmd:result>
                </gmd:DQ_DomainConsistency>
            </gmd:report>                                  
            <gmd:lineage>
                <gmd:LI_Lineage>
                    <gmd:statement>
                        <gco:CharacterString>Some information about the lineage of the service</gco:CharacterString>
                    </gmd:statement>
                </gmd:LI_Lineage>
            </gmd:lineage>
        </gmd:DQ_DataQuality>
    </gmd:dataQualityInfo>
```