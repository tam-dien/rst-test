.. file-id: 4474
.. generated: 2025-11-06T03:45:01.775103Z

Directive Stress Suite
======================

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_5.png
    :alt: diagram
    :align: right
    :width: 120px
.. image:: /images/example_3.png
    :alt: diagram
    :align: right
    :width: 75%
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 10

.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 5

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. code-block:: bash

    echo hello
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: bash

    echo hello

.. separator: 3

.. code-block:: bash

    echo hello
.. note::

    Fusce nec tellus sed augue semper porta.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 120px
.. admonition:: Important

    Curabitur sodales ligula in libero.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_41.png
    :align: center
    :width: 50%

    Test only.
.. figure:: /images/fig_28.png
    :align: right
    :width: 50%

    Performance case.
.. figure:: /images/fig_39.png
    :align: left
    :width: 50%

    Caption with :code:`inline`.

.. separator: 9

.. figure:: /images/fig_90.png
    :align: right
    :width: 480px

    Demo figure.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_22.png
    :align: right
    :width: 50%

    Performance case.
.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. code-block:: json

    { "k": "v" }

.. separator: 4

.. image:: /images/example_1.png
    :alt: example
    :align: left
    :width: 50%
.. code-block:: bash

    echo hello
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")
.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 50%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_40.png
    :align: right
    :width: 480px

    Performance case.
.. figure:: /images/x.png
    :width: 200px
