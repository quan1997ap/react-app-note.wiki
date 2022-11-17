## Docs
  **INTL (i18n) docs:**
  https://github.com/formatjs/react-intl/blob/master/docs/Components.md#formattedmessage

  **Formik+YUP:**
  https://jaredpalmer.com/formik/docs/tutorial#getfieldprops

## Basic form validate onSubmit
https://codesandbox.io/s/78lfg?file=/index.js

## Basic form validate onchange
```
import { useParams } from "react-router-dom";
import * as yup from 'yup';
import { useFormik } from 'formik';
import Button from '@material-ui/core/Button';
import TextField from '@material-ui/core/TextField';

const validationSchema = yup.object({
    email: yup
        .string('Enter your email')
        .email('Enter a valid email')
        .required('Email is required'),
    password: yup
        .string('Enter your password')
        .min(8, 'Password should be of minimum 8 characters length')
        .required('Password is required'),
});


//   https://formik.org/docs/examples/with-material-ui Be aware that <Field>, <FastField>, <ErrorMessage>, connect(), and <FieldArray> will NOT work with useFormik()
export const DetailTopic = () => {
    let { topicId } = useParams();
    // console.log(topicId)
    const formik = useFormik({
        initialValues: {
            email: 'foobar@example.com',
            password: 'foobar',
        },
        validationSchema: validationSchema,
        validateOnBlur: true,
        validateOnChange: true,
        onSubmit: (values) => {
            alert(JSON.stringify(values, null, 2));
        },
    });

    return (
        <div>
            <form onSubmit={formik.handleSubmit}>
                <TextField
                    fullWidth
                    id="email"
                    name="email"
                    label="Email"
                    value={formik.values.email}
                    onChange={formik.handleChange}
                    onBlur={formik.handleBlur}
                    error={ ( formik.touched.email || formik.dirty.email ) && Boolean(formik.errors.email)}
                    helperText={ ( formik.touched.email || formik.dirty.email ) && formik.errors.email}
                />
                <TextField
                    fullWidth
                    id="password"
                    name="password"
                    label="Password"
                    type="password"
                    value={formik.values.password}
                    onChange={formik.handleChange}
                    onBlur={formik.handleBlur}
                    error={  ( formik.touched.password || formik.dirty.password ) && Boolean(formik.errors.password)}
                    helperText={  ( formik.touched.password || formik.dirty.password ) &&  formik.errors.password}
                />
                <Button color="primary" variant="contained" fullWidth type="submit"
                 disabled={!Boolean(formik.isValid)} 
                 onClick={ () => { console.log(formik) }}
                >
                    Submit - {Boolean(formik.errors)}
                </Button>
            </form>
        </div>
    );
}
```

## Set form value
- Set trucw
```
    const initialValues = {
        email: 'foobar@example.com',
        password: 'foobar',
    };
    // console.log(topicId)
    const formik = useFormik({
        initialValues
    });

    <Button color="primary" variant="contained" fullWidth type="submit"
        onClick={ () => {
        initialValues.email = "new usernam";
        formik.initialValues.password = "new pass";
        console.log(formik)
        formik.setFieldTouched('loginUsername', true, true);
    }}
    >
        Set form value
    </Button>
```