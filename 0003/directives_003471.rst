.. file-id: 3471
.. generated: 2025-11-06T03:45:01.609822Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 5

.. figure:: /images/fig_35.png
    :align: right
    :width: 120px

    Test only.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Curabitur sodales ligula in libero.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_55.png
    :align: center
    :width: 240px

    Performance case.
.. figure:: /images/fig_20.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.
.. image:: /images/example_4.png
    :alt: example
    :align: right
    :width: 120px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: bash

    echo hello
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_89.png
    :align: left
    :width: 240px

    Demo figure.
.. image:: /images/example_3.png
    :alt: figure
    :align: center
    :width: 50%
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_76.png
    :align: center
    :width: 480px

    Sample caption.
.. figure:: /images/fig_98.png
    :align: center
    :width: 120px

    Caption with *emphasis*.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: bash

    echo hello
.. code-block:: text

    console.log("hello")
.. code-block:: bash

    echo hello

.. separator: 4

.. note::

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_35.png
    :align: center
    :width: 75%

    Demo figure.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 5

.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 3

.. admonition:: Heads up

    Curabitur sodales ligula in libero.
.. figure:: /images/fig_32.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_64.png
    :align: left
    :width: 75%

    Performance case.
.. code-block:: text

    console.log("hello")
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_84.png
    :align: center
    :width: 120px

    Demo figure.
.. figure:: /images/fig_95.png
    :align: left
    :width: 75%

    Performance case.

