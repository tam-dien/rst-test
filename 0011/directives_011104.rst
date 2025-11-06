.. file-id: 11104
.. generated: 2025-11-06T03:45:02.990844Z

Directive Stress Suite
======================

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. code-block:: text

    console.log("hello")

.. separator: 3

.. figure:: /images/fig_71.png
    :align: right
    :width: 240px

    Sample caption.
.. code-block:: yaml

    key: value
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 3

.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 4

.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
.. code-block:: bash

    echo hello

.. separator: 2

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')

.. separator: 6

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 480px
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 2

.. image:: /images/example_7.png
    :alt: diagram
    :align: center
    :width: 50%

.. separator: 2

.. image:: /images/example_9.png
    :alt: diagram
    :align: left
    :width: 50%

.. separator: 7

.. admonition:: Important

    Curabitur sodales ligula in libero.

.. separator: 3

.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_6.png
    :alt: figure
    :align: left
    :width: 120px
.. image:: /images/example_3.png
    :alt: example
    :align: right
    :width: 75%
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 75%
.. image:: /images/example_7.png
    :alt: diagram
    :align: center
    :width: 50%
.. code-block:: json

    { "k": "v" }

.. separator: 3

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample
