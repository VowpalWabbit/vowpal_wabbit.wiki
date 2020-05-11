# Current
```C
float get_topic_prediction(example* ec, size_t i);  // i=0 to max topic -1 
float get_label(example* ec); 
float get_importance(example* ec); 
float get_initial(example* ec); 
float get_prediction(example* ec); 
float get_cost_sensitive_prediction(example* ec); 
v_array<float>& get_cost_sensitive_prediction_confidence_scores(example* ec); 
uint32_t* get_multilabel_predictions(example* ec, size_t& len); 
float get_action_score(example* ec, size_t i); 
size_t get_action_score_length(example* ec); 
size_t get_tag_length(example* ec); 
const char* get_tag(example* ec); 
size_t get_feature_number(example* ec); 
float get_confidence(example* ec); 
feature* get_features(vw& all, example* ec, size_t& feature_number); 
void return_features(feature* f); 
void add_constant_feature(vw& all, example* ec); 
void add_label(example* ec, float label, float weight = 1, float base = 0); 

void copy_example_data(bool audit, example*, example*, size_t, void (*copy_label)(void*, void*)); 
void copy_example_metadata(bool audit, example*, example*); 
void copy_example_data(bool audit, example*, example*);  // metadata + features, don't copy the label 
void clear_example_data(example&);                       // don't clear the label 
void move_feature_namespace(example* dst, example* src, namespace_index c); 
```

# Deprecate
TBD 

# Proposed
TBD

Ideally, we would be at a point where prediction and label can be removed from the example object by the time the API is ready. However, in case we don't get there let's flesh out how things are right now.


An example is composed of:
- Features -> map<namespace_index, feature_space>
    - Where feature_space -> hash[], value[]
- Prediction
    - prediction_type
    - prediction_data
- Label
    - label_type
    - label_data
- _Metadata_:
    - Interactions - **required**
    - ft_offset - **required**
    - tag - **required**
    - Weight - **required**
    - num_features - maybe expose?
    - total_sum_feat_sq - maybe expose?
    - partial_prediction - maybe expose?
    - loss - maybe expose?
    - example_counter - _internal_
    - updated_prediction - _internal_
    - confidence - _internal_
    - test_only - _internal_
    - end_pass - _internal_
    - sorted - _internal_

### Features
```C
vw_status example_get_feature_space_indices(const vw_example*, const unsigned char** indices, int* length);
// invalidates pointers
vw_status example_push_feature_space_index(vw_example*, int value);
// invalidates pointers
vw_status example_remove_feature_space_index(vw_example*, int index);

vw_status example_get_feature_space_copy(const vw_example*, int index, vw_feature_space*);
vw_status example_assign_feature_space(vw_example*, int index, const vw_feature_space*);

vw_status feature_space_copy(const vw_feature_space*, vw_feature_space*);

vw_status allocate_feature_space(vw_feature_space**);
vw_status deallocate_feature_space(vw_feature_space*);

vw_status feature_space_get_features(vw_feature_space*, uint64_t** ft_indices, float** ft_values, int* length);
// invalidates pointers
vw_status feature_space_push_feature(vw_feature_space*, uint64_t ft_index, float ft_value);
// invalidates pointers
vw_status feature_space_remove_feature(vw_feature_space*, int index);

```

### Prediction
*NOTE*: Further higher level objects are required here.
```C
enum prediction_type
{
    scalar,
    scalars,
    a_s,
    decision_scores,
    multiclass,
    multilabels,
    prob
}

ErrorCode get_prediction(example*, prediction_type type, void** out_prediction);
ErrorCode set_prediction(example*, prediction_type type, void* prediction);
```
### Label
*NOTE*: Further higher level objects are required here.
```C
enum label_type
{
  empty,
  simple,
  multi,
  cs,
  cb,
  ccb,
  slates,
  cb_eval,
  multilabels,
}

ErrorCode get_label(example*, label_type type, void** out_label);
ErrorCode set_label(example*, label_type type, void* label);
```

### ~~Interactions~~ Cut from API v1

### Other Metadata
```C
vw_status example_get_feature_offset(const vw_example*, int* feature_offset);
vw_status example_set_feature_offset(vw_example*, int feature_offset );

vw_status example_get_tag(const vw_example*, const char** tag);
vw_status example_set_tag(vw_example*, const char* tag, int length);

vw_status example_get_weight(const vw_example*, float* weight);
vw_status example_set_weight(vw_example*, float weight);
ErrorCode set_example_weight(example*, float tag);
```