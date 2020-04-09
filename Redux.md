
# Redux

**Re: {connect}**
```
import { connect } from "react-redux";
import { fetchPosts } from "../actions";

...

const mapStateToProps = state => {
  return { piece: state.pieceOfState };
};

export default connect(
  mapStateToProps,
  { fetchPosts }
)(ComponentName);
```

The connect() function connects a React component to a Redux store.

It provides its connected component with the pieces of the data it needs from the store, and the functions it can use to dispatch actions to the store. Takes care of the store.dispatch().