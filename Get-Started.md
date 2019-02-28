# Quick Start

``import { Unit, Result } from '../../utils/GPAC';``

``var Unit = new Unit(that.data.subjects[i].subjectName, that.data.subjects[i].credit, that.data.subjects[i].type)// Each Unit is one subject``

``var GPAs = [Unit,Unit,Unit];``
``var gpaCalculator = new Result(GPAs) //Result takes a Unit Array, represents a list of subj`ects.``
`var finalGPA = gpaCalculator.getGPA(); // get the final GPA, simple right?`

