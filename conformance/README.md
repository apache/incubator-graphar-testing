<!--
  Licensed to the Apache Software Foundation (ASF) under one
  or more contributor license agreements.  See the NOTICE file
  distributed with this work for additional information
  regarding copyright ownership.  The ASF licenses this file
  to you under the Apache License, Version 2.0 (the
  "License"); you may not use this file except in compliance
  with the License.  You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

  Unless required by applicable law or agreed to in writing,
  software distributed under the License is distributed on an
  "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
  KIND, either express or implied.  See the License for the
  specific language governing permissions and limitations
  under the License.
-->

# Conformance cases

Test cases that every GraphAr implementation runs: C++, Java, Spark, Go, Rust and others. Each case is a small dataset, a description of one call, and the expected result as plain files, so an implementation needs no other implementation to run them. The format was agreed in [apache/incubator-graphar#1063](https://github.com/apache/incubator-graphar/issues/1063).

The C++ library is the reference implementation. Where it differs from the [format specification](https://github.com/apache/incubator-graphar/blob/main/docs/specification/format.md), the specification decides, and C++ is fixed.

## Layout

```
conformance/
  metadata/<case>/      cases that read only the YAML metadata
  data/<case>/          cases that also read data files
```

Every case directory contains:

- `case.json`: what to run;
- `expected.json`: the expected result or error;
- `graph/`: the dataset, entered through the file that `case.json` names.

## case.json

| Field | Meaning |
|---|---|
| `name` | The case path below `conformance/`, for example `metadata/unknown-fields`. |
| `description` | What the case checks, for people. |
| `operation` | The call to run, see below. |
| `graph` | The graph YAML, relative to the case directory. |
| `reads_data` | `false` if the case reads only metadata. An implementation without a data reader runs only these. |
| `stage` | Optional. `load` or `validate` when the specification requires that a particular step reports the error. |

An operation may add its own fields.

## expected.json

Either a result:

```json
{ "result": { "...": "..." } }
```

or an error kind:

```json
{ "error": "missing_required_field" }
```

Values are typed so that every language reads them the same way:

- INT64 values are objects `{"type": "int64", "value": "100"}`, because many JSON parsers read numbers as doubles. Lists of INT64 values, such as `degrees`, are lists of decimal strings.
- Strings and booleans are plain JSON values.
- Lists whose order is not defined by the format, such as `adj_lists`, are sorted.

Error messages are never compared. The runner loads the graph and then validates it. The case passes if one of these steps reports the expected error kind, unless `stage` names one step.

### Error kinds

| Kind | Meaning |
|---|---|
| `missing_required_field` | A required metadata field is missing or empty, for example the `type` of a vertex. |

New kinds are added together with the first case that needs them.

## Operations

### load_graph_info

Loads the graph YAML and the vertex and edge YAML files it lists. The result:

- `name`: the graph name;
- `vertices`: for each vertex type, `type`, `chunk_size` and `property_groups`;
- `edges`: for each edge type, `src_type`, `edge_type`, `dst_type`, `chunk_size`, `src_chunk_size`, `dst_chunk_size`, `directed`, the sorted names of its `adj_lists` and its `property_groups`.

A property group has `file_type` and `properties`. A property has `name`, `data_type` and `is_primary`. Vertices and edges are listed in the order of the graph YAML.

### degrees

Returns the number of edges of each vertex in a range, from the offset files of an ordered adjacency list. Extra fields in `case.json`: `edge` (`src_type`, `edge_type`, `dst_type`), `adj_list`, and `range` with INT64 `begin` (included) and `end` (excluded). The result has `degrees`, one value per vertex of the range, and their `sum`.

### degree_stats

Returns statistics of the vertex degrees of one ordered adjacency list, from its offset files. Extra fields in `case.json`: `edge` and `adj_list`, as for `degrees`. With `ordered_by_source` these are out-degrees, with `ordered_by_dest` in-degrees. The result has these INT64 values for the whole vertex type:

- `edges`: the number of edges, so the average degree is `edges` divided by the vertex count;
- `max_degree`: the largest degree;
- `vertices_with_edges`: the number of vertices whose degree is not 0.

`vertex_chunks` holds the same three values for each vertex chunk, in the order of the chunks. An implementation that has no statistics per chunk compares only the values for the whole type.

## Damaged files

Some cases check that a call does not read files it does not need. Those files are replaced with text that is not a valid data file, and `case.json` lists them in `damaged_files`. If an implementation reads one of them, the call fails or returns a wrong result.

For example, `data/degrees-damaged-adjacency` damages every adjacency file. `degrees` must still return the right counts, while reading the neighbors of a vertex fails.
