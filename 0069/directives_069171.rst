.. file-id: 69171
.. generated: 2025-11-06T03:45:14.395976Z

Directive Stress Suite
======================

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 7

.. figure:: /images/fig_22.png
    :align: left
    :width: 120px

    Sample caption.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: json

    { "k": "v" }

.. separator: 3

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value
.. image:: /images/example_3.png
    :alt: figure
    :align: center
    :width: 480px
.. image:: /images/example_5.png
    :alt: diagram
    :align: right
    :width: 75%
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_41.png
    :align: left
    :width: 240px

    Test only.
.. figure:: /images/fig_55.png
    :align: left
    :width: 480px

    Caption with *emphasis*.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 50%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python

    print('hello')
.. figure:: /images/fig_58.png
    :align: center
    :width: 50%

    Test only.
.. image:: /images/example_6.png
    :alt: example
    :align: right
    :width: 240px
.. figure:: /images/fig_47.png
    :align: left
    :width: 480px

    Performance case.

.. separator: 3

.. code-block:: python

    print('hello')
.. figure:: /images/fig_90.png
    :align: center
    :width: 50%

    Sample caption.
.. figure:: /images/fig_52.png
    :align: left
    :width: 75%

    Caption with :code:`inline`.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_64.png
    :align: left
    :width: 50%

    Test only.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_3.png
    :alt: diagram
    :align: left
    :width: 480px
.. image:: /images/example_9.png
    :alt: icon
    :align: center
    :width: 50%
.. note::

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_26.png
    :align: center
    :width: 75%

    Test only.
.. image:: /images/example_6.png
    :alt: icon
    :align: left
    :width: 240px
.. note::

    Curabitur sodales ligula in libero.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_1.png
    :alt: example
    :align: center
    :width: 240px
.. figure:: /images/fig_57.png
    :align: left
    :width: 50%

    Caption with :code:`inline`.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Curabitur sodales ligula in libero.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. admonition:: FYI

    Curabitur sodales ligula in libero.
